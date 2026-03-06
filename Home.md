```mermaid
architecture-beta
    group api(cloud)[Container]

    service db(database)[PostgreSQL] in api
    service redis(disk)[Redis] in api
    service server(server)[API CoreData] in api
    service prometheus(server)[Prometheus] in api
    service grafana(disk)[Grafana] in api

    db:L -- R:server
    redis:T -- B:server

    server:L -- R:prometheus
    prometheus:B -- T:grafana
```

## CoreData Service

Welcome to the official documentation of the **CashFlow CoreData Service**.

This service is responsible for managing the **master data** of the CashFlow ecosystem — providing structured, validated, and reusable information across the platform.

## Purpose

CoreData centralizes application base information such as:

- Categories
- Tags

This service **does not handle financial transactions or balance calculations**.  

### API Documentation

The complete API contract — including request bodies, responses, and validation rules — is available through the [OpenAPI](https://peralta-cashflow.github.io/CashFlow-API-CoreData/) specification provided by the project.

Developers integrating with this API should also consult the OpenAPI documentation to understand the available endpoints and their usage.

## Architecture Role

Within the CashFlow microservices architecture, CoreData acts as:

- A **Master Data Provider**
- A **low-volatility domain**
- A **shared reference service** for other APIs

## Repository

The full source code for this service is available in this [repository](https://github.com/Peralta-CashFlow/CashFlow-API-CoreData)