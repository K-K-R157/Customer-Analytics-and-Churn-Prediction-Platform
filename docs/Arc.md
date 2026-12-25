# ChurnWise – Customer Analytics & Churn Prediction Platform

## 1. Project Overview

**Project Name:** ChurnWise

**Project Type:** Full-stack Data Analytics, Data Engineering and Machine Learning Platform.

**Objective:** Build an end-to-end platform that helps a telecom company understand customer behaviour, analyse customer churn, identify customers at risk of leaving, and make data-driven retention decisions.

### Core capabilities

1. Customer data management.
2. Data cleaning and exploratory data analysis.
3. Interactive churn analytics.
4. Customer segmentation and filtering.
5. Automated ETL pipeline.
6. Data quality monitoring.
7. Machine Learning-based churn prediction.
8. REST API development using FastAPI.
9. PostgreSQL database connectivity.
10. Interactive business dashboard.

### Target users

- Business Analyst – analyses customer behaviour.
- Data Analyst – explores customer churn trends.
- Data Engineer – monitors data pipelines and quality.
- Business Manager – views KPIs and business recommendations.
- System Administrator – manages data and pipeline execution.

---

# 2. Technology Stack

| Layer             | Technology                  | Purpose                      |
| ----------------- | --------------------------- | ---------------------------- |
| Frontend          | React.js                    | User interface               |
| Styling           | Tailwind CSS                | Responsive design            |
| Charts            | Recharts                    | Interactive visualisations   |
| Backend           | Python + FastAPI            | REST API backend             |
| Data processing   | Pandas, NumPy               | Cleaning and transformation  |
| Database          | PostgreSQL                  | Persistent data storage      |
| ORM               | SQLAlchemy                  | Python database connectivity |
| Data validation   | Pydantic                    | API input validation         |
| Data analysis     | Pandas, Matplotlib, Seaborn | EDA                          |
| Machine Learning  | Scikit-learn                | Churn prediction             |
| Model persistence | Joblib                      | Save and load trained model  |
| ETL               | Python scripts              | Extract, transform and load  |
| Logging           | Python logging              | Pipeline and error logs      |
| API testing       | Swagger UI, Postman         | Test APIs                    |
| Version control   | Git + GitHub                | Source code management       |
| Development       | VS Code + GitHub Copilot    | Coding assistance            |

**Important:** Power BI will be used as a separate business intelligence reporting tool. It can connect to PostgreSQL or exported analytical tables. The React dashboard and Power BI report are two separate interfaces serving related purposes.

### Later extensions

- Azure Data Factory – cloud ETL orchestration.
- Azure Data Lake Storage – cloud data storage.
- Databricks / PySpark – distributed data processing.
- Docker – containerisation.
- GitHub Actions – automated testing and deployment.

Do not introduce all these extensions in the first version.

---

# 3. Overall System Architecture

```text
                    CUSTOMER DATA
                         |
                  CSV / API / JSON
                         |
                         v
              PYTHON ETL PIPELINE
           Extract → Transform → Validate
                         |
                         v
                  POSTGRESQL DB
                         |
             +-----------+-----------+
             |                       |
             v                       v
       ANALYTICS MODULE        ML MODULE
       SQL + Pandas            Scikit-learn
             |                       |
             v                       v
       ANALYTICAL DATA         TRAINED MODEL
             |                       |
             +-----------+-----------+
                         |
                         v
                  FASTAPI BACKEND
              REST API + Pydantic
                         |
                         v
                  REACT FRONTEND
                         |
          +--------------+--------------+
          |              |              |
          v              v              v
       Dashboard      Customers      Predictions
          |
          v
     Power BI Reports
```

### Data flow

1. Admin uploads a customer CSV file.
2. Python ETL reads the file.
3. Pandas cleans and transforms records.
4. Data quality checks identify invalid records.
5. Valid records are inserted into PostgreSQL.
6. SQL and Pandas generate analytical summaries.
7. Scikit-learn predicts customer churn risk.
8. FastAPI provides analytics and prediction endpoints.
9. React displays the information.
10. Power BI presents business reporting.

---

# 4. Frontend Design – Complete Application Screens

The application should have a professional SaaS-style dashboard.

## Global layout

### Sidebar navigation

1. Overview
2. Customer Analytics
3. Customer Management
4. Churn Prediction
5. Customer Segmentation
6. Data Management
7. ETL Pipeline
8. Data Quality
9. ML Model Insights
10. Reports
11. Settings

### Top navigation bar

- ChurnWise logo.
- Current page title.
- Global search.
- Date range selector.
- Notification icon.
- User profile.
- Database connection status.

---

# 5. Screen 1 – Overview Dashboard

This is the main screen that appears after login.

### KPI cards

Display:

| KPI                     | Meaning                                |
| ----------------------- | -------------------------------------- |
| Total Customers         | Total number of unique customers       |
| Active Customers        | Customers who have not churned         |
| Churned Customers       | Customers who have left                |
| Churn Rate              | Percentage of customers who churned    |
| Average Tenure          | Average customer subscription duration |
| Average Monthly Charges | Average monthly customer bill          |

Churn rate formula:

Churn Rate = (Churned Customers / Total Customers) × 100

### Dashboard charts

**Chart 1: Customer Churn Distribution**

- Active customers.
- Churned customers.

Use a donut chart.

**Chart 2: Monthly Churn Trend**

- Month on X-axis.
- Churn rate on Y-axis.

Use a line chart.

**Chart 3: Churn by Contract Type**

- Month-to-month.
- One year.
- Two years.

Use a bar chart.

**Chart 4: Churn by Internet Service**

- DSL.
- Fiber optic.
- No internet service.

Use a bar chart.

**Chart 5: Customer Tenure Distribution**

Show how many customers fall into different tenure groups.

**Chart 6: Monthly Charges Distribution**

Show how customer charges are distributed.

### Business insights panel

Show automatically generated observations such as:

- Month-to-month customers have a higher churn rate than long-term contract customers.
- Customers with lower tenure may have higher churn risk.
- Certain payment methods may be associated with higher churn.

These insights must be calculated from actual loaded data, not hardcoded statements.

### Global filters

- Date range, where dates support the selected analysis.
- Contract type.
- Internet service.
- Payment method.
- Gender.
- Customer status.

All dashboard charts should respond to applicable filters.

---

# 6. Screen 2 – Customer Analytics

This screen provides detailed churn analysis.

### Churn Analysis Type Selector

At the top, provide a dropdown:

**Select Analysis Type**

Options:

1. Overall Churn Analysis
2. Churn by Contract Type
3. Churn by Tenure
4. Churn by Internet Service
5. Churn by Payment Method
6. Churn by Monthly Charges
7. Churn by Customer Demographics
8. Churn by Additional Services

When a user selects an option, the screen should update the charts and related KPIs.

For example:

**Selected: Churn by Contract Type**

Display:

- Churn rate for month-to-month customers.
- Churn rate for one-year customers.
- Churn rate for two-year customers.
- Customer count for each contract.
- Comparison chart.
- Key findings.

### Additional analysis filters

- Churn status: All / Churned / Active.
- Contract type.
- Tenure range.
- Monthly charges range.
- Internet service.
- Payment method.

### Important analytical metrics

- Customer churn rate.
- Customer retention rate.
- Average tenure.
- Average monthly revenue.
- Churn by customer segment.

Do not call this selector a choice between different ML target types. The model's target remains whether a customer churned or did not churn. These selections change the analytical dimension.

---

# 7. Screen 3 – Customer Management

This screen displays all customer records.

### Customer table

Columns:

| Column           | Description                          |
| ---------------- | ------------------------------------ |
| Customer ID      | Unique customer identifier           |
| Gender           | Customer gender                      |
| Senior Citizen   | Whether customer is a senior citizen |
| Tenure           | Subscription duration                |
| Contract         | Contract category                    |
| Internet Service | Type of service                      |
| Monthly Charges  | Monthly bill                         |
| Total Charges    | Total billed amount                  |
| Payment Method   | Payment category                     |
| Churn Status     | Active / Churned                     |

### Functionalities

- Search by customer ID.
- Filter by churn status.
- Filter by contract type.
- Filter by tenure.
- Sort by monthly charges.
- Pagination.
- View customer details.
- Export filtered records as CSV.

### Customer detail page

When a user clicks a customer record, show:

- Customer profile.
- Subscription information.
- Billing information.
- Services used.
- Churn status.
- ML-predicted churn risk, if a prediction is available.
- Prediction timestamp and model version.

Do not expose unnecessary personal information.

---

# 8. Screen 4 – Customer Segmentation

This screen groups customers into meaningful business categories.

### Segmentation options

**By Tenure**

- New customers: 0–12 months.
- Medium-term customers: 13–36 months.
- Long-term customers: more than 36 months.

**By Monthly Charges**

- Low charges.
- Medium charges.
- High charges.

Use configurable thresholds, not arbitrary assumptions presented as industry standards.

**By Contract**

- Month-to-month.
- One-year.
- Two-year.

**By Customer Status**

- Active.
- Churned.

### Segment analysis

For every segment, display:

- Number of customers.
- Churn rate.
- Average tenure.
- Average monthly charges.
- Retention rate.

### Business recommendation examples

- Review retention offers for new customers with high churn rates.
- Investigate billing-related dissatisfaction in relevant customer segments.
- Consider long-term contract incentives if the analysis supports them.

Recommendations must be generated from measured patterns and labelled as suggestions, not proven causes.

---

# 9. Screen 5 – Churn Prediction

This is one of the most important screens.

The user should be able to enter customer information and get a churn prediction.

### Prediction input form

Divide the form into sections.

**A. Customer Information**

- Gender.
- Senior Citizen.
- Partner.
- Dependents.

**B. Subscription Information**

- Tenure (months).
- Contract Type.
- Phone Service.
- Multiple Lines.
- Internet Service.

**C. Internet Services**

- Online Security.
- Online Backup.
- Device Protection.
- Tech Support.
- Streaming TV.
- Streaming Movies.

**D. Billing Information**

- Paperless Billing.
- Payment Method.
- Monthly Charges.
- Total Charges.

### Prediction button

`Predict Churn Risk`

When clicked:

1. Validate input.
2. Send a POST request to FastAPI.
3. Backend loads the saved ML model.
4. Model generates churn probability.
5. Backend returns prediction and risk category.
6. Frontend displays the result.

### Prediction result design

Example:

Customer Churn Prediction

- Churn probability: 82%.
- Risk category: High.
- Model: Random Forest.
- Model version: v1.
- Prediction date: Actual timestamp.

Use three risk categories:

| Probability   | Risk category |
| ------------- | ------------- |
| Below 30%     | Low           |
| 30%–69.99%    | Medium        |
| 70% and above | High          |

These are initial product thresholds. They can be adjusted after model evaluation and business review.

### Result section

Display:

- Churn probability.
- Predicted status.
- Risk category.
- Important model features, if supported by the model.
- Suggested retention actions.

Important: A model's feature importance does not prove that a feature caused churn. Present explanations carefully.

### Two prediction modes

**Mode 1: Single Customer Prediction**

Enter one customer's details and predict churn.

**Mode 2: Bulk Customer Prediction**

Upload a CSV file containing multiple customer records.

The system should:

- Validate file columns.
- Reject or report invalid rows.
- Run predictions for valid rows.
- Show low-, medium- and high-risk counts.
- Allow exporting the prediction results.

Bulk predictions should never silently discard invalid rows.

---

# 10. Screen 6 – Data Management

This screen manages incoming datasets.

### Upload dataset

Support:

- CSV.
- JSON, as a later extension.

Show:

- File name.
- Upload date.
- File size.
- Number of records.
- Upload status.

### Dataset information

- Total rows.
- Total columns.
- Column names.
- Data types.
- Missing-value counts.
- Duplicate counts.

### Dataset actions

- Preview data.
- Run validation.
- Run ETL pipeline.
- View rejected records.
- Download validation report.

The first version should use CSV as the primary input format.

---

# 11. Screen 7 – ETL Pipeline Monitoring

This is the Data Engineering part of the project.

### Pipeline workflow

Display the pipeline visually:

Extract → Transform → Validate → Load → Analytics Refresh

### Extract

- Read uploaded CSV file.
- Identify columns.
- Count input records.
- Record file information.

### Transform

- Standardise column names.
- Handle missing values according to column rules.
- Convert numeric and date types.
- Remove or flag duplicates.
- Standardise categorical values.

### Validate

Check:

- Customer ID must not be null.
- Customer ID must be unique.
- Tenure must be non-negative.
- Monthly charges must be valid.
- Total charges must be numeric.
- Churn must contain valid target values.
- Required columns must exist.

### Load

- Insert valid records into PostgreSQL.
- Update existing records using a defined upsert strategy.
- Record rejected records separately.

### Pipeline execution history

Display:

| Field            | Example                    |
| ---------------- | -------------------------- |
| Pipeline ID      | ETL-001                    |
| File             | customer_data.csv          |
| Start Time       | Actual execution time      |
| Records Read     | Actual count               |
| Records Loaded   | Actual count               |
| Records Rejected | Actual count               |
| Duration         | Actual duration            |
| Status           | Success / Failed / Partial |

### Pipeline controls

- Run Pipeline.
- View Logs.
- Retry Failed Run.
- Download Report.

Only show success after the backend reports that the job completed successfully.

For the first version, use a Python background job or a separate ETL command. Later, integrate a scheduler or Azure Data Factory.

---

# 12. Screen 8 – Data Quality

This screen should show the quality of the incoming data.

### Data quality metrics

- Completeness.
- Uniqueness.
- Validity.
- Consistency.
- Accuracy checks where a trustworthy reference is available.

### Quality checks

| Check             | Example                        |
| ----------------- | ------------------------------ |
| Missing values    | Customer ID is missing         |
| Duplicate records | Duplicate customer ID          |
| Invalid values    | Negative tenure                |
| Wrong data type   | Monthly charges stored as text |
| Invalid category  | Unknown contract value         |
| Schema mismatch   | Required column missing        |

### Quality report

Display:

- Total records checked.
- Valid records.
- Invalid records.
- Warning count.
- Error count.
- Quality score, if you define a transparent scoring formula.

Allow the user to download rejected records and the validation report.

Do not automatically delete every missing value. Define a treatment rule for each column and keep an audit trail.

---

# 13. Screen 9 – ML Model Insights

This screen explains how the churn prediction model performs.

### Model training information

- Model name.
- Training date.
- Dataset version.
- Training record count.
- Testing record count.
- Feature count.
- Model version.

### Models to compare

1. Logistic Regression.
2. Decision Tree.
3. Random Forest.

Start with Logistic Regression as a baseline, then compare the other models.

### Evaluation metrics

- Accuracy.
- Precision.
- Recall.
- F1-score.
- ROC-AUC.
- Confusion Matrix.

### Visualisations

- Confusion matrix heatmap.
- ROC curve.
- Precision-recall curve.
- Feature importance.
- Model comparison chart.

### Model management

- View current model.
- View previous evaluation results.
- Select a model for deployment after evaluation.
- Display deployed model version.

Do not automatically select the model with the highest accuracy. Compare recall, precision, F1-score, ROC-AUC and business costs, especially because missing a genuinely high-risk customer may be expensive.

---

# 14. Screen 10 – Reports

Provide downloadable reports for:

- Overall churn analysis.
- Contract-wise churn.
- Customer segmentation.
- High-risk customers.
- Data quality.
- ETL execution history.
- ML evaluation.

Formats:

- CSV.
- PDF, as a later extension.

Power BI should provide a separate interactive business reporting experience.

---

# 15. PostgreSQL Database Design

Create a database named `churnwise_db`.

Suggested tables:

### customers

- customer_id – Primary Key.
- gender.
- senior_citizen.
- partner.
- dependents.
- tenure.
- contract.
- churn_status.

### customer_services

- customer_id – Foreign Key.
- phone_service.
- multiple_lines.
- internet_service.
- online_security.
- online_backup.
- device_protection.
- tech_support.
- streaming_tv.
- streaming_movies.

### customer_billing

- customer_id – Foreign Key.
- paperless_billing.
- payment_method.
- monthly_charges.
- total_charges.

### dataset_uploads

- upload_id.
- file_name.
- upload_timestamp.
- total_records.
- upload_status.

### etl_runs

- run_id.
- upload_id.
- start_time.
- end_time.
- records_read.
- records_loaded.
- records_rejected.
- status.
- error_message.

### data_quality_results

- result_id.
- run_id.
- check_name.
- failed_records.
- severity.
- details.

### churn_predictions

- prediction_id.
- customer_id, nullable for anonymous single-customer predictions.
- prediction_probability.
- predicted_status.
- risk_category.
- model_version.
- prediction_timestamp.

### ml_model_registry

- model_id.
- model_name.
- model_version.
- evaluation_metrics.
- model_path.
- training_timestamp.
- deployment_status.

Use proper foreign keys, indexes and constraints. Avoid storing the same customer information in multiple tables unnecessarily.

---

# 16. FastAPI REST API Design

Base URL: `/api/v1`

### Dashboard APIs

- GET `/dashboard/summary`
- GET `/dashboard/churn-trend`
- GET `/dashboard/churn-by-contract`
- GET `/dashboard/churn-by-service`

### Customer APIs

- GET `/customers`
- GET `/customers/{customer_id}`
- GET `/customers/search`

### Analytics APIs

- GET `/analytics/churn`
- GET `/analytics/segments`
- GET `/analytics/customer-tenure`

### Prediction APIs

- POST `/predictions/single`
- POST `/predictions/bulk`
- GET `/predictions/history`

### Data APIs

- POST `/data/upload`
- GET `/data/uploads`
- GET `/data/preview/{upload_id}`

### ETL APIs

- POST `/etl/run`
- GET `/etl/runs`
- GET `/etl/runs/{run_id}`
- GET `/etl/runs/{run_id}/logs`

### Data quality APIs

- GET `/quality/summary`
- GET `/quality/results`
- GET `/quality/rejected-records`

### ML APIs

- GET `/ml/models`
- GET `/ml/models/active`
- GET `/ml/models/metrics`

Use Pydantic request and response schemas, proper HTTP status codes and error handling.

Long-running ETL and bulk prediction tasks should run asynchronously rather than blocking normal API requests.

---

# 17. Python ETL and Automation Design

Create reusable Python modules.

### ETL execution flow

1. Read input file.
2. Validate schema.
3. Clean and transform data.
4. Run data quality checks.
5. Separate valid and rejected rows.
6. Load valid records into PostgreSQL.
7. Record execution details.
8. Refresh analytical summaries where required.
9. Generate an execution report.

### Automation

For the first version:

- Use Windows Task Scheduler or a simple Python scheduler.
- Run the ETL process at a scheduled time.
- Write execution logs.
- Handle failed jobs.
- Avoid processing the same input file twice unintentionally.

The pipeline should support incremental loads using a stable customer ID and a documented update strategy.

---

# 18. Machine Learning Design

### Dataset

Use the IBM Telco Customer Churn dataset.

Source:
[https://www.kaggle.com/datasets/blastchar/telco-customer-churn](https://www.kaggle.com/datasets/blastchar/telco-customer-churn)

### Target column

`Churn`

- Yes = Customer churned.
- No = Customer remained.

### ML workflow

```text
Raw Dataset
     |
Data Cleaning
     |
Feature Engineering
     |
Categorical Encoding
     |
Train-Test Split
     |
Model Training
     |
Model Evaluation
     |
Save Model
     |
FastAPI Prediction
```

### Important ML rules

- Separate features from the target.
- Use a stratified train-test split initially.
- Fit preprocessing only on training data.
- Use a Scikit-learn Pipeline to prevent preprocessing leakage.
- Compare a baseline model with more advanced models.
- Evaluate recall and precision, not just accuracy.
- Keep the test set separate from model selection.
- Save the preprocessing pipeline together with the trained model.
- Track the model version used for each prediction.

---

# 19. Recommended Project Folder Structure

```text
ChurnWise/
│
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   │   ├── Dashboard/
│   │   │   ├── Analytics/
│   │   │   ├── Customers/
│   │   │   ├── Predictions/
│   │   │   ├── Segmentation/
│   │   │   ├── DataManagement/
│   │   │   ├── ETLPipeline/
│   │   │   ├── DataQuality/
│   │   │   ├── MLInsights/
│   │   │   └── Reports/
│   │   ├── services/
│   │   ├── hooks/
│   │   └── utils/
│   └── package.json
│
├── backend/
│   ├── app/
│   │   ├── main.py
│   │   ├── api/
│   │   │   └── v1/
│   │   ├── schemas/
│   │   ├── models/
│   │   ├── services/
│   │   ├── repositories/
│   │   ├── database/
│   │   └── core/
│   └── requirements.txt
│
├── data_engineering/
│   ├── ingestion/
│   ├── transformations/
│   ├── validation/
│   ├── loading/
│   ├── pipelines/
│   └── logs/
│
├── machine_learning/
│   ├── notebooks/
│   ├── preprocessing/
│   ├── training/
│   ├── evaluation/
│   ├── models/
│   └── prediction/
│
├── sql/
│   ├── schema.sql
│   ├── indexes.sql
│   └── analytics_queries.sql
│
├── powerbi/
│   └── reports/
│
├── tests/
│   ├── test_api/
│   ├── test_etl/
│   └── test_ml/
│
├── docs/
│   ├── architecture.md
│   ├── database_design.md
│   └── api_documentation.md
│
├── .env.example
├── .gitignore
└── README.md
```

---

# 20. Development Phases

Build the application in this exact order.

### Phase 1 – Frontend foundation

- Set up React and Tailwind CSS.
- Create sidebar and top navigation.
- Create dashboard layout.
- Create customer table.
- Create prediction form.
- Create ETL and data quality screens.
- Use mock data initially.

### Phase 2 – Python data analysis

- Download dataset.
- Understand all columns.
- Clean data using Pandas.
- Perform EDA.
- Create analysis charts.
- Write business findings.

### Phase 3 – SQL and PostgreSQL

- Install PostgreSQL.
- Create database.
- Create tables.
- Load cleaned records.
- Write SQL analytical queries.
- Connect Python with PostgreSQL.

### Phase 4 – ETL pipeline

- Create ingestion scripts.
- Implement transformations.
- Add validation rules.
- Load valid records.
- Log rejected records.
- Store pipeline execution history.

### Phase 5 – Machine Learning

- Train Logistic Regression.
- Train Decision Tree.
- Train Random Forest.
- Compare evaluation metrics.
- Save the selected model and preprocessing pipeline.

### Phase 6 – FastAPI backend

- Create REST API.
- Connect database.
- Create dashboard endpoints.
- Create customer endpoints.
- Create prediction endpoints.
- Add ETL execution endpoints.
- Add input validation and exception handling.

### Phase 7 – Frontend integration

- Replace mock data with real API responses.
- Connect dashboard.
- Connect customer search and filters.
- Connect single and bulk predictions.
- Connect ETL status and logs.
- Add loading, empty and error states.

### Phase 8 – Power BI

- Connect PostgreSQL.
- Create analytical data model.
- Create DAX measures.
- Build interactive dashboards.
- Add slicers and filters.

### Phase 9 – Testing and deployment

- Test API endpoints.
- Test ETL validation.
- Test ML predictions.
- Test database constraints.
- Test frontend integration.
- Write README and architecture documentation.
- Deploy only after the local version works.

---

# 21. Final Deliverables

The completed project should demonstrate:

1. A working React dashboard.
2. Customer analytics with dynamic filters.
3. Customer management and CSV export.
4. Single-customer churn prediction.
5. Bulk churn prediction.
6. Customer segmentation.
7. Python ETL pipeline.
8. Data quality checks and rejected-record reports.
9. PostgreSQL database.
10. FastAPI REST backend.
11. Trained and evaluated ML model.
12. Power BI business dashboard.
13. Automated pipeline execution.
14. GitHub documentation and architecture diagram.

**Development principle:** Build one working feature at a time. Do not ask Copilot to generate the entire application in a single prompt. First create the project structure, then implement and test each module, and integrate them progressively.

The first milestone should be a working frontend with realistic sample data. The second should connect it to the real Python and PostgreSQL backend. The third should add the trained ML model and automated ETL pipeline.
