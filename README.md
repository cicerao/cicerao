## Cicero Meschke

I build data platforms and the AI that sits on top of them. Most of my work has been with manufacturing and forestry operations, on Snowflake, Databricks, and Microsoft Fabric, and lately with Claude reading governed data through MCP.

My production code lives in private company repositories. What you find here are working samples on synthetic data, built the way I work every day: the definition is written first, the tests gate every change, and I read every line before it is committed.

### Projects

**[executive-insights](https://github.com/cicerao/executive-insights)** · [live dashboards](https://cicerao.github.io/executive-insights/)
Dashboards that explain themselves, the way I build them for leadership every day. Each sentence next to a number is built from computed facts and checked, numbers shared across dashboards must agree before anything is published, and a drivers page shows how harvest and cost per ton track machine availability, with a backtest and a what if. Python, plain JavaScript with D3, GitHub Pages.

**[platform-case-study](https://github.com/cicerao/platform-case-study)**
Six years running one data platform for an industrial group: 50+ source systems, 300+ daily users in 20 departments. No code. How it grew, six decisions with what each one cost, and the four I would make differently today.

**[unity-catalog-field-guide](https://github.com/cicerao/unity-catalog-field-guide)**
Unity Catalog, GenAI, and Databricks Apps from the seat of the person who runs the platform. What to do, what to avoid, and why, in six short chapters with SQL for three domains: HR, finance, and field operations. It says which parts I ran in production and which I know from the documentation.

**[snowflake-ai-field-guide](https://github.com/cicerao/snowflake-ai-field-guide)**
AI on governed data in Snowflake, in seven short chapters: access before AI, the definition as a semantic view, whose rights Cortex Analyst, Search, and Agents use, evaluation, cost, and what makes people keep using an assistant. Each script says what ran in production and what comes from the documentation.

**[field-analytics-assistant](https://github.com/cicerao/field-analytics-assistant)**
An AI analytics product in small scale. Governed metrics with one written definition each, an MCP server that puts them in front of Claude, access by role, data contracts that stop a bad file at the door, and an evaluation set that has to pass before anything ships. It covers field production, dealer sales, and machine telemetry in the shape of the John Deere Operations Center API. Python, DuckDB, PySpark, Streamlit, GitHub Actions.

**[migration-parity](https://github.com/cicerao/migration-parity)**
Moving tables from one database to another and proving the numbers match before anyone is asked to trust the new place. A manifest that says what "the same" means, a reconciliation that names the row and the column, six planted defects that it has to catch, and the cutover and rollback plan. Python, SQLite, DuckDB.

**[dbt-otif](https://github.com/cicerao/dbt-otif)**
One metric, on time in full, from raw orders and invoices to a governed definition. A written rule with an owner, model contracts, unit tests for the rule, a second calculation that has to agree, and a semantic model that any tool can ask by name. dbt, MetricFlow, DuckDB.

**[hr-policy-rag](https://github.com/cicerao/hr-policy-rag)**
Retrieval over HR policy documents. Access by role is applied before anything is ranked, a question the documents do not cover gets no answer, and a golden set of 35 questions measures retrieval before any model writes a sentence. Python, BM25, embeddings, pgvector design.

**[mlflow-champion-challenger](https://github.com/cicerao/mlflow-champion-challenger)**
Model promotion for predictive maintenance. Every candidate is tracked in MLflow, a written rule decides whether it replaces the current model, and the scoring job follows a registry alias, so promoting or rolling back needs no deploy. Python, XGBoost, MLflow.

### How to reach me

Orlando, FL. [linkedin.com/in/cicerovm](https://www.linkedin.com/in/cicerovm) or cicerao@gmail.com.
