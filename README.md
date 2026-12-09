# Data-Analytics-and-Engineering

I created this study guide for two kinds of readers: people getting started with data analytics and engineering, and practitioners who want to brush up on a specific topic. I prepared the material drawing on my experience in Trust & Safety analytics at Google, where my work involved writing SQL, defining metrics, and building dashboards to support decisions.

Each folder covers a subject area and breaks it down into focused study files. You can start with a foundational concept like a data mart, work through a design question like what one row in a fact table represents, or go directly to a topic like SQL query optimization. The same structure makes it easy to revisit individual concepts when preparing for data interviews at Google and other Big Tech companies.

## Repository guide

| Folder | What you can study |
| --- | --- |
| [Data Foundations](./Data_Foundations/) | Core concepts such as data marts and how they organize data around a business need. |
| [Data Modeling](./Data_Modeling/) | Warehouse design and how fact tables represent business events at a defined level of detail. |
| [Data Engineering](./Data_Engineering/) | Concepts such as data enrichment and how it adds context to records. |
| [Data Operations](./Data_Operations/) | Security and governance, including how access to data and its use are managed. |
| [Python](./Python/) | Python study material for working with data. |
| [SQL](./SQL/) | SQL concepts, including query optimization and performance. |

## How to use this guide

**If you're starting out**, begin with Data Foundations, then explore Data Modeling. Take an example like an order containing three items and ask yourself what a row in a sales table represents. If each row represents one item, how would you count orders? Carry that question into the SQL section to connect a modelling decision to an analytical result.

**If you're brushing up or preparing for interviews**, pick one question and try answering it before opening the study file. For example, how would you investigate a slow SQL query? Use the relevant notes to check your answer, then explain what you would examine first and why.


## How the topics fit together

Suppose a customer places one order containing three items. How do we turn those records into a reliable order count?

```mermaid
flowchart TD
    A["Foundations · Define what counts as an order"]
    B["Engineering · Prepare the order records"]
    C["Modeling · Store one row per order item"]
    D["SQL · Count distinct order IDs"]
    E["Python · Check the result against sample orders"]
    F["Operations · Control access to customer data"]

    A --> B --> C
    C --> D --> E
    F -.-> B
    F -.-> C
```

The example order produces three item rows. Counting rows gives **3**, while counting distinct order IDs gives **1**.
