# 🧠 CashFlow – CoreData Service

Welcome to the official documentation of the **CashFlow CoreData Service**.

This service is responsible for managing the **master data** of the CashFlow ecosystem — providing structured, validated, and reusable information across the platform.

---

## 🎯 Purpose

CoreData centralizes application base information such as:

- Categories
- Accounts
- Institutions
- Tags
- Currencies
- Application settings

This service **does not handle financial transactions or balance calculations**.  

---

## 🏗 Architecture Role

Within the CashFlow microservices architecture, CoreData acts as:

- A **Master Data Provider**
- A **low-volatility domain**
- A **shared reference service** for other APIs