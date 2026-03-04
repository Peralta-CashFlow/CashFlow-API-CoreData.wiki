```mermaid
erDiagram
   direction LR
   Category ||--o{ Tag : contains
   Category {
      long id
      string name
      string color
      string icon
      boolean active
      long userId
   }
   Tag {
      long id
      string name
      Category category
   }
```

Category domain is used to, as its name suggests, categorize financial transactions in order to make it easier to identify spending and income patterns, organize financial records, and generate meaningful insights.

A category represents a logical classification of a transaction, such as "Food", "Salary", "Transport" or "Entertainment". 
Each category can optionally include a color and an icon to improve visual identification within the user interface.

Also, categories can have at most 10 [Tags](https://github.com/Peralta-CashFlow/CashFlow-API-CoreData/wiki/Tag),
tags act as secondary classification elements, allowing more granular grouping within a category. 

For example, a "Food" category may contain tags such as "Restaurant", "Groceries", or "Delivery". 
This enables more detailed filtering, reporting, and analysis without increasing the number of primary categories.

Tags are optional and are designed to enhance flexibility while maintaining structural consistency across the system.

# Services

Here we have detailed informations about the services related to `API-CoreData` **Category** domain such as request parameters needed, endpoint and a flowchart.

## Registration

To register a new category, you need to provide the following information:

- **name**: Category name;
- **color**: The color in HEX format (optional);
- **icon**: An icon that refers to the category (optional);

The system will validate the information received to check if all data is valid and if the 
category does not already exists.

### Endpoint

`[POST] /api/core/category`

### Flowchart

```mermaid
flowchart
    A((START)) --> B
    B{Request valid?} -- Yes --> C
    B -- No --> D[Return 400 Bad Request]
    C[Check if category already exists] --> E
    E{Category already exists?} -- No --> F
    E -- Yes --> G[Return 409 Conflict]
    F[Save new user] --> H[Return 200 Create]

    style A stroke:#FF6D00
    style D stroke:#D50000
    style G stroke:#D50000
    style H stroke:#00C853
```

## Listing

To list categories you can use the following filters:

- **pageNumber**: The page number to retrieve (optional, default is 0);
- **pageSize**: The number of items per page (optional, default is 10);
- **search**: A search term to filter categories by name (optional);

### Endpoint

`[GET] /api/core/category/list`

### Flowchart

```mermaid
flowchart
    A((START)) --> B
    B{Cache exists for request parameters?} -- No --> D[Query database for categories]
    B -- Yes --> C[Return 200 - Cached response]
    D --> E[Return 200 - Categories list]

    style A stroke:#FF6D00
    style C stroke:#00C853
    style E stroke:#00C853
```