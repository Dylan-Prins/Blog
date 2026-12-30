---
author: Dylan Prins
title: "Azure Monitor health models in Bicep"
date: 2026-12-30T09:00:00+01:00
description: Model a workload in Azure Monitor health models with Bicep, so you get one alert when customers are affected and can trace it to the cause.
tags:
    - Azure
    - Bicep
    - Azure Monitor
    - Observability
    - Platform Engineering
draft: false
---

**At a glance:** describe what your workload has to do for its customers in an Azure Monitor health model, and alert on that outcome instead of on every metric underneath it.

| Problem | With a health model |
| --- | --- |
| One slow database sets off separate alerts for the database, the API, and the frontend. | The signals roll up into one health state, and you can alert on that state alone. |
| An alert names a resource but doesn't say whether customers are affected. | The model links each resource to the customer flow that depends on it. |
| Alert rules drift apart when they are created by hand for each resource. | The entities, thresholds, and alerts live in one Bicep file that goes through review. |

How much alert noise this removes depends on your current rules, so count the alerts per incident before and after you switch.

Azure Monitor health models became [generally available](https://techcommunity.microsoft.com/blog/azureobservabilityblog/azure-monitor-health-models-is-generally-available/4560478) in November 2026. There is now a stable API version, `2026-11-01`, which makes this a good time to put a model in source control.

The example in this post models one customer flow, placing an order. The flow needs an API on App Service, a SQL database, and a Key Vault.

## How a health model works

A health model is an Azure resource of type `Microsoft.CloudHealth/healthmodels`. It reads telemetry that Azure Monitor already has, so there is no extra agent or second copy of your data. You build it from these parts:

- Entities are the things that can be healthy or not. An entity can be an Azure resource, or something without a resource ID such as "Place orders". Every model also has a root entity for the workload as a whole.
- Signals measure an entity. A signal can be a platform metric, a Log Analytics query, a PromQL query, or the Azure Resource Health status.
- Relationships connect a parent to the children it depends on.

Each entity is `Healthy`, `Degraded`, `Unhealthy`, or `Unknown`. By default it takes the worst state of its own signals and its children, and passes that state up to its parents.

## A webshop platform as an example

This is a health model I built for a webshop platform:

[![Health model graph of a webshop. The Front Door mollie entity is unhealthy, and that state is passed up through Azure Front Door and Webshop to the root. All other entities are healthy.](webshop-health-model.png)](webshop-health-model.png)

The left branch has the Front Door entities with the container apps behind them. The right branch, "Platformdiensten" (platform services), has the Service Bus with its queues, the storage account, and the Key Vault.

Only "Front Door mollie" has a failing signal of its own. The red line shows how that state travels up through "Azure Front Door" and "Webshop" to the root. The `mollie` container app underneath it is healthy, and so are the other two Front Door entities, so I'd start looking at the Front Door side of that one connection.

The model also shows what isn't affected: the queues, storage, and Key Vault are all green.

## Start with the customer flow

If you import a whole resource group and work upwards from there, you get a list of resources with colours. Microsoft's [health modeling guidance](https://learn.microsoft.com/en-us/azure/azure-monitor/health-models/health-modeling) starts from the other end, with what the customer needs to be able to do.

The webshop model above is grouped by platform layer, which works well for finding the cause. The example in the rest of this post is grouped by customer flow, so that the alert says what the customer notices.

For the order flow, the model looks like this:

| Entity | Signal | Effect on "Place orders" |
| --- | --- | --- |
| Orders API | HTTP 5xx responses | Passes its state on unchanged |
| Orders database | Availability | Passes its state on unchanged |
| Key Vault | Availability | At most degraded |

The Key Vault row assumes that the API caches its secrets. It can keep taking orders for a while when the vault is down, so an unhealthy vault should only degrade the flow. That is what the `Limited` impact setting does. If your application reads the vault on every request, leave the impact on `Standard`.

There is also a `Suppressed` setting, which passes nothing to the parent. It fits something like a reporting job that you want to see in the model but that never stops an order.

## Example: the order flow in Bicep

The template expects an existing App Service, SQL database, Key Vault, and action group. The workload resources share one resource group. The health model goes into a resource group of its own.

You need permission to create resources in the model's resource group, and to assign roles in the workload's resource group.

### 1. Give the model read access

The model reads metrics with its managed identity, and Azure doesn't assign the roles for you. It needs Reader on the resources it represents. If you add log or Prometheus signals later, it also needs Monitoring Reader on those workspaces.

Save this as `reader.bicep`:

```bicep
targetScope = 'resourceGroup'

param principalId string

var readerRoleId = subscriptionResourceId(
  'Microsoft.Authorization/roleDefinitions',
  'acdd72a7-3385-48ef-bd42-f606fba81ae7'
)

resource reader 'Microsoft.Authorization/roleAssignments@2022-04-01' = {
  name: guid(resourceGroup().id, principalId, readerRoleId)
  properties: {
    principalId: principalId
    principalType: 'ServicePrincipal'
    roleDefinitionId: readerRoleId
  }
}
```

### 2. Define the model

Save this as `health-model.bicep`, next to `reader.bicep`:

```bicep
targetScope = 'resourceGroup'

param location string = resourceGroup().location
param workloadResourceGroupName string
param apiName string
param sqlServerName string
param databaseName string
param keyVaultName string
param actionGroupId string

var workloadScope = resourceGroup(workloadResourceGroupName)

// Degraded below 100% availability, unhealthy below 99%.
var availabilityRules = {
  degradedRule: {
    operator: 'LessThan'
    threshold: 100
  }
  unhealthyRule: {
    operator: 'LessThan'
    threshold: 99
  }
}

resource api 'Microsoft.Web/sites@2024-04-01' existing = {
  name: apiName
  scope: workloadScope
}

resource sqlServer 'Microsoft.Sql/servers@2021-11-01' existing = {
  name: sqlServerName
  scope: workloadScope

  resource database 'databases' existing = {
    name: databaseName
  }
}

resource keyVault 'Microsoft.KeyVault/vaults@2023-07-01' existing = {
  name: keyVaultName
  scope: workloadScope
}

resource healthModel 'Microsoft.CloudHealth/healthmodels@2026-11-01' = {
  name: 'hm-orders'
  location: location
  identity: {
    type: 'SystemAssigned'
  }
  properties: {}
}

module reader 'reader.bicep' = {
  scope: workloadScope
  params: {
    principalId: healthModel.identity.principalId
  }
}

resource identity 'Microsoft.CloudHealth/healthmodels/authenticationsettings@2026-11-01' = {
  parent: healthModel
  name: 'model-identity'
  properties: {
    authenticationKind: 'ManagedIdentity'
    managedIdentityName: 'SystemAssigned'
  }
  dependsOn: [
    reader
  ]
}

resource placeOrders 'Microsoft.CloudHealth/healthmodels/entities@2026-11-01' = {
  parent: healthModel
  name: 'place-orders'
  properties: {
    displayName: 'Place orders'
    alerts: {
      unhealthy: {
        severity: 'Sev1'
        description: 'Customers may be unable to place orders.'
        actionGroupIds: [
          actionGroupId
        ]
      }
    }
  }
}

resource ordersApi 'Microsoft.CloudHealth/healthmodels/entities@2026-11-01' = {
  parent: healthModel
  name: 'orders-api'
  properties: {
    displayName: 'Orders API'
    signalGroups: {
      azureResource: {
        authenticationSetting: identity.name
        azureResourceId: api.id
        signals: [
          {
            name: 'http-5xx'
            displayName: 'HTTP 5xx responses'
            signalKind: 'AzureResourceMetric'
            metricNamespace: 'Microsoft.Web/sites'
            metricName: 'Http5xx'
            aggregationType: 'Total'
            timeGrain: 'PT5M'
            refreshInterval: 'PT1M'
            dataUnit: 'Count'
            evaluationRules: {
              degradedRule: {
                operator: 'GreaterThan'
                threshold: 0
              }
              unhealthyRule: {
                operator: 'GreaterThan'
                threshold: 10
              }
            }
          }
        ]
      }
    }
  }
}

resource ordersDatabase 'Microsoft.CloudHealth/healthmodels/entities@2026-11-01' = {
  parent: healthModel
  name: 'orders-database'
  properties: {
    displayName: 'Orders database'
    signalGroups: {
      azureResource: {
        authenticationSetting: identity.name
        azureResourceId: sqlServer::database.id
        signals: [
          {
            name: 'availability'
            displayName: 'Database availability'
            signalKind: 'AzureResourceMetric'
            metricNamespace: 'Microsoft.Sql/servers/databases'
            metricName: 'availability'
            aggregationType: 'Average'
            timeGrain: 'PT1M'
            refreshInterval: 'PT1M'
            dataUnit: 'Percent'
            evaluationRules: availabilityRules
          }
        ]
      }
    }
  }
}

resource secrets 'Microsoft.CloudHealth/healthmodels/entities@2026-11-01' = {
  parent: healthModel
  name: 'key-vault'
  properties: {
    displayName: 'Key Vault'
    impact: 'Limited'
    signalGroups: {
      azureResource: {
        authenticationSetting: identity.name
        azureResourceId: keyVault.id
        signals: [
          {
            name: 'availability'
            displayName: 'Key Vault availability'
            signalKind: 'AzureResourceMetric'
            metricNamespace: 'Microsoft.KeyVault/vaults'
            metricName: 'Availability'
            aggregationType: 'Average'
            timeGrain: 'PT5M'
            refreshInterval: 'PT5M'
            dataUnit: 'Percent'
            evaluationRules: availabilityRules
          }
        ]
      }
    }
  }
}

resource rootToFlow 'Microsoft.CloudHealth/healthmodels/relationships@2026-11-01' = {
  parent: healthModel
  name: 'root-to-place-orders'
  properties: {
    parentEntityName: healthModel.name
    childEntityName: placeOrders.name
  }
}

resource flowToApi 'Microsoft.CloudHealth/healthmodels/relationships@2026-11-01' = {
  parent: healthModel
  name: 'place-orders-to-api'
  properties: {
    parentEntityName: placeOrders.name
    childEntityName: ordersApi.name
  }
}

resource flowToDatabase 'Microsoft.CloudHealth/healthmodels/relationships@2026-11-01' = {
  parent: healthModel
  name: 'place-orders-to-database'
  properties: {
    parentEntityName: placeOrders.name
    childEntityName: ordersDatabase.name
  }
}

resource flowToKeyVault 'Microsoft.CloudHealth/healthmodels/relationships@2026-11-01' = {
  parent: healthModel
  name: 'place-orders-to-key-vault'
  properties: {
    parentEntityName: placeOrders.name
    childEntityName: secrets.name
  }
}
```

The root entity has the same name as the health model, which is why the first relationship uses `healthModel.name` as its parent.

The thresholds are examples. Ten server errors in five minutes is a lot for a quiet internal API and very little for a busy shop, so look at your own metrics first. The SQL availability metric is either 0% or 100% for each minute, so one bad minute makes the database unhealthy straight away.

### 3. Deploy it

```bash
az deployment group create \
  --name health-model-orders \
  --resource-group rg-health-demo \
  --template-file health-model.bicep \
  --parameters \
    workloadResourceGroupName='rg-orders-demo' \
    apiName='<app-service-name>' \
    sqlServerName='<sql-server-name>' \
    databaseName='<database-name>' \
    keyVaultName='<key-vault-name>' \
    actionGroupId='<action-group-resource-id>'
```

Open the model in the Azure portal to see the graph. The Timeline view shows how the states changed, with 30 days of history.

If you already split your platform by lifecycle, as in [Smaller Azure deployments with deployment stacks]({{< relref "posts/deployment-stacks" >}}), the health model is a good candidate for its own deployment. You can then tune a threshold without touching the workload.

## Watch for Unknown states

An entity becomes `Unknown` when the model has no data for it, for example because a role assignment is missing. By default, the parent leaves unknown children out of its calculation. "Place orders" can therefore look healthy while the model has no idea how the database is doing.

You also won't get an alert for it, because alerts only exist for `Degraded` and `Unhealthy`. Check the graph after the first deployment and make sure every entity has a real state before you rely on the alert.

Also check what a metric can't tell you. The SQL `availability` metric only counts failures caused by the Azure SQL service. A firewall rule that blocks your API still shows 100%, and so does a database that nobody connects to. In this model, the HTTP 5xx signal has to catch that. A log query that counts completed orders would be a stronger signal on "Place orders" itself.

## Move your alerts over

Adding a resource to a health model doesn't turn off its existing alert rules, so you can receive two alerts for one problem. A careful order is:

1. Deploy the model without the `alerts` block.
2. When an existing alert fires, compare it with the state in the model.
3. Add the health alert once the model matches what happened.
4. Disable the old rules that the model now covers.

Some resource alerts are still useful for the team that owns the component. A disk that fills up in a week needs a ticket, even though customers don't notice anything today.

## What it costs

You pay per signal per month. These are the pay-as-you-go list prices for West Europe in December 2026, from the [Azure Retail Prices API](https://learn.microsoft.com/en-us/rest/api/cost-management/retail-prices/azure-retail-prices):

| Signal | USD per month |
| --- | --- |
| Metric or Prometheus | 0.30 |
| Log query, every minute | 3.00 |
| Log query, every 5 minutes | 1.50 |
| Log query, every 10 minutes | 1.00 |
| Log query, every 15 minutes or longer | 0.50 |
| Azure Resource Health | Free |

Dynamic thresholds have a separate meter of 0.10 per month. The three metric signals in the template come to about 0.90 per month.

A log query that runs every minute costs ten times as much as a metric signal, so match the refresh interval to how often the data changes. Check the [Azure Monitor pricing page](https://azure.microsoft.com/pricing/details/monitor/) for your own region and agreement.

## Limits to know about

- A model can hold 10,000 entities, with up to 50 signals per entity and 10 discovery rules per model.
- The identity can read resources in other subscriptions, but only within the same Microsoft Entra tenant.
- There is no maintenance mode. Use alert processing rules to silence notifications during planned work.
- Pushing health reports from your own code is still in preview.
- Microsoft recommends deploying the model in a different region and subscription from the resources it watches, so that an outage doesn't take both down.

Begin with one flow that people call you about when it breaks. You can add a second flow to the same model, or nest several models under one for the whole platform.

## References

- [Health models in Azure Monitor](https://learn.microsoft.com/en-us/azure/azure-monitor/health-models/overview)
- [Health model concepts](https://learn.microsoft.com/en-us/azure/azure-monitor/health-models/concepts)
- [Create a health model with Bicep](https://learn.microsoft.com/en-us/azure/azure-monitor/health-models/tutorial-bicep)
- [Bicep reference for health model entities](https://learn.microsoft.com/en-us/azure/templates/microsoft.cloudhealth/2026-11-01/healthmodels/entities)
- [Health models FAQ](https://learn.microsoft.com/en-us/azure/azure-monitor/health-models/health-models-faq)
- [Health model service limits](https://learn.microsoft.com/en-us/azure/azure-monitor/fundamentals/service-limits#azure-monitor-health-models)
- [Azure SQL Database availability metric](https://learn.microsoft.com/en-us/azure/azure-sql/database/monitoring-metrics-alerts)
