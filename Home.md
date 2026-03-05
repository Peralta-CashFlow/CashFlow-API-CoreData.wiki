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

## 🧠 CoreData Service

Welcome to the official documentation of the **CashFlow CoreData Service**.

This service is responsible for managing the **master data** of the CashFlow ecosystem — providing structured, validated, and reusable information across the platform.

## 🎯 Purpose

CoreData centralizes application base information such as:

- Categories
- Tags

This service **does not handle financial transactions or balance calculations**.  

## 🏗 Architecture Role

Within the CashFlow microservices architecture, CoreData acts as:

- A **Master Data Provider**
- A **low-volatility domain**
- A **shared reference service** for other APIs