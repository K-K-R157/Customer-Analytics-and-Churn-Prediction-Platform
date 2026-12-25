# Architecture

```mermaid
flowchart LR
  CSV[Customer CSV] --> Upload[Upload API or ETL CLI]
  Upload --> Validate[Normalize and validate]
  Validate -->|Valid rows, upsert by ID| DB[(MySQL 8)]
  Validate -->|Invalid rows| Rejects[Rejected record audit]
  DB --> Train[scikit-learn training]
  Train --> Models[Versioned joblib pipelines]
  DB --> API[FastAPI analytics and customer API]
  Models --> API
  API --> UI[React dashboard]
  DB --> BI[Power BI, separate report]
```

The CSV's customer ID is the stable update key. The relational tables keep customer profile, services, and billing data separate. Uploads and ETL runs provide an audit trail. The API uses current customer data for analytics and the active saved model for prediction.

The IBM Telco CSV has no month-by-month churn events. The application reports current snapshot metrics; a real trend requires event dates or monthly snapshots.
