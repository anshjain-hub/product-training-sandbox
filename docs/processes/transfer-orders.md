# Transfer Orders

## Overview
Transfer orders move inventory between locations in HotWax Commerce.

## Statuses
| Status | Meaning |
|--------|---------|
| Pending Fulfillment | Created in NetSuite, waiting to ship |
| Approved | Active, being picked |
| Pending Receipt | Shipped, waiting at destination |
| Received | All items received successfully |

## Lifecycle
1. Created in NetSuite
2. Imported into HotWax Commerce
3. Fulfilled via Store Fulfillment App
4. Received at destination via Inventory Receiving App
5. Synced back to NetSuite as Received
