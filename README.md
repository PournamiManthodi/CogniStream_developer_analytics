# 🚀 CogniStream — Developer Activity Analytics

**An end-to-end Data Analytics project exploring developer activity patterns, coding behavior, platform usage, and workflow transitions across GitHub, Slack, and IDE platforms.**

![Python](https://img.shields.io/badge/Python-Data%20Processing-blue?logo=python&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-Analytics-blue?logo=postgresql&logoColor=white)
![ClickHouse](https://img.shields.io/badge/ClickHouse-Database-yellow?logo=clickhouse&logoColor=black)
![Power BI](https://img.shields.io/badge/Power%20BI-Dashboard-yellow?logo=powerbi&logoColor=black)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-150458?logo=pandas&logoColor=white)
![Polars](https://img.shields.io/badge/Polars-Data%20Processing-cyan)
![GitHub](https://img.shields.io/badge/GitHub-Version%20Control-black?logo=github&logoColor=white)

## 📌 Project Overview

CogniStream is an end-to-end developer analytics project designed to analyze activity patterns across development and collaboration platforms.

The project integrates developer activity data from three sources:

- **GitHub:** Tracks repository-related development activities.
- **Slack:** Captures communication and collaboration events.
- **IDE:** Records coding-related activities and development duration.

The project processes approximately **299,924 activity records** to explore developer workflows, daily activity patterns, platform usage, coding duration, and context switching.

Using Python for data processing, ClickHouse for analytical storage, SQL for data analysis, and Power BI for visualization, CogniStream transforms raw activity data into structured insights.

## 🎯 Project Objectives

- Analyze developer activity across GitHub, Slack, and IDE platforms.
- Integrate multi-source activity data into a unified dataset.
- Perform data cleaning, preprocessing, and validation.
- Identify daily developer activity patterns.
- Analyze platform usage and activity distribution.
- Explore context switching between development and collaboration tools.
- Examine recorded coding duration and candidate focus patterns.
- Develop an interactive Power BI dashboard to visualize developer workflows.
- Present analytical findings through data-driven visualizations.

## 📊 Dataset Description

The project uses three developer activity datasets.

| Dataset | Records | Description |
|---|---:|---|
| GitHub Activity | 99,972 | Repository and development events |
| IDE Activity | 100,000 | Coding activities and duration |
| Slack Activity | 99,952 | Communication and collaboration events |
| **Total** | **299,924** | **Combined activity records** |

### Unified Dataset

The three cleaned datasets are combined into a unified dataset containing **299,924 records and 13 columns**.

| Attribute | Description |
|---|---|
| event_id | Unique identifier for each event |
| source_row_number | Original source row reference |
| developer_id | Developer identifier |
| event_time | Event timestamp |
| source | Activity source: GitHub, Slack, or IDE |
| event_type | Type of activity event |
| duration_minutes | Recorded activity duration |
| channel | Slack channel information |
| language | Programming language information |
| repository | GitHub repository information |
| branch | GitHub branch information |
| event_date | Extracted event date |
| event_hour | Extracted event hour |

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| Python | Data processing and automation |
| Pandas | Data manipulation and analysis |
| Polars | Efficient data processing |
| NumPy | Numerical operations |
| SQL | Analytical queries and transformations |
| ClickHouse | Analytical database |
| Power BI | Interactive dashboard and visualization |
| Matplotlib | Data visualization |
| Git | Version control |
| GitHub | Repository management and documentation |
| VS Code | Development environment |

## 🔍 Analytical Workflow

### 1. Data Collection and Inspection

- Loaded developer activity datasets from GitHub, Slack, and IDE sources.
- Examined dataset dimensions, columns, and data types.
- Checked missing values and duplicate records.
- Inspected timestamp formats and activity distributions.

### 2. Data Cleaning and Preparation

- Identified duplicate records across the source datasets.
- Removed duplicate records while preserving original raw files.
- Prepared individual cleaned datasets.
- Standardized the data structure for integration.
- Validated timestamp formats and required fields.

### 3. Data Integration

Combined the three cleaned datasets into a single unified dataset.

The resulting dataset contains:

- 299,924 activity records.
- 13 attributes.
- Developer identifiers and event timestamps.
- Activity source and event information.
- Derived event date and hour attributes.

### 4. Data Quality Validation

Performed validation checks to ensure the reliability of the unified dataset.

Validation included:

- Duplicate event ID checks.
- Exact duplicate record checks.
- Missing required value checks.
- Invalid timestamp checks.
- Event date and hour consistency checks.

The validated unified dataset contained zero duplicate event IDs, zero exact duplicate rows, zero missing required values, and zero invalid timestamps in the reported validation results.

### 5. ClickHouse Database Integration

Integrated the processed datasets into ClickHouse for structured storage and analytical querying.

Database tables include:

- `github_events`
- `slack_events`
- `ide_events`
- `unified_events`

ClickHouse supports analytical queries over the combined developer activity data.

### 6. SQL Analytics

Developed SQL queries to explore different aspects of developer workflows.

**Daily Developer Activity Analysis**

- Total events per developer.
- Daily activity patterns.
- Activity distribution across platforms.
- Developer-wise activity comparisons.

**Platform Usage Analysis**

- IDE activity counts.
- GitHub activity counts.
- Slack activity counts.
- Platform usage percentages.

**Context Switching Analysis**

- Transitions between activity sources.
- Developer workflow patterns.
- Context-switching metrics.

**Candidate Focus Analysis**

- Recorded IDE coding duration.
- Developer-day coding activity.
- High, moderate, and low candidate focus classifications based on predefined duration thresholds.

*Candidate focus is an activity-based proxy and does not directly measure psychological focus or productivity.*

### 7. Dashboard Development

Prepared dashboard summary data using SQL and developed an interactive Power BI dashboard to present developer activity and workflow analytics.

The dashboard brings together key activity indicators and visualizations to make the analytical results easier to understand.

## 📈 Power BI Dashboard

The CogniStream dashboard provides an interactive overview of developer activity across GitHub, Slack, and IDE platforms.

### Dashboard Preview

The Power BI dashboard provides a visual overview of the project's climate and energy metrics.

**Dashboard screenshot:**

## 📊 CogniStream Power BI Dashboard

<p align="center">
  <img src="Cognistream_Screenshot%20.png" alt="CogniStream Power BI Dashboard" width="100%">
</p>

**Power BI report file:** `dashboard/AtmoSync_Dashboard.pbix`

Open the `.pbix` file using Microsoft Power BI Desktop to explore the report.

*Ensure both dashboard files exist at these paths in your repository. Replace the screenshot reference if your image has a different filename.*

### Dashboard Highlights

**1. Developer Activity Overview**

- Total developers.
- Total activity events.
- IDE activity.
- GitHub activity.
- Slack activity.

**2. Daily Activity Trends**

- Developer activity over time.
- Daily event distribution.
- Platform-wise activity trends.

**3. Platform Usage Analysis**

- Comparison of IDE, GitHub, and Slack activities.
- Platform usage percentages.
- Distribution of activity across development tools.

**4. Developer Comparison**

- Developer-wise activity analysis.
- Most active developers.
- Comparison of activity across platforms.

**5. Coding and Focus Analysis**

- Total recorded coding duration.
- IDE activity patterns.
- Candidate focus classifications.

**6. Context Switching Analysis**

- Activity source transitions.
- Context-switching metrics.
- Developer workflow comparisons.

### Dashboard Interactivity

The dashboard supports interactive exploration through relevant filters, KPI cards, and visualizations, allowing users to examine developer activity across dates, developers, and platforms.

## 🏗️ Project Architecture

The CogniStream analytical workflow follows this structure:

```text
     Developer Activity Sources
                 |
        -------------------
        |        |        |
      GitHub   Slack     IDE
        |        |        |
        -------------------
                 |
                 v
       Python Data Processing
                 |
                 v
       Data Cleaning & Validation
                 |
                 v
         Unified Event Dataset
                 |
                 v
          ClickHouse Database
                 |
                 v
           SQL Analytics
                 |
        ---------------------
        |         |         |
      Daily    Context    Candidate
     Activity  Switching   Focus
        |         |         |
        ---------------------
                 |
                 v
       Dashboard Summary Data
                 |
                 v
          Power BI Dashboard
                 |
                 v
       Developer Workflow Insights
```

## 📁 Repository Structure

```text
CogniStream_developer_analytics/
│
├── data/
│   ├── raw/
│   │   ├── github_events.csv
│   │   ├── slack_events.csv
│   │   └── ide_activity.csv
│   │
│   └── processed/
│       ├── github_events_cleaned.csv
│       ├── slack_events_cleaned.csv
│       ├── ide_activity_cleaned.csv
│       └── unified_events.csv
│
├── src/
│   └── processing/
│       ├── inspect_datasets.py
│       ├── clean_datasets.py
│       ├── prepare_unified_events.py
│       ├── validate_unified_events.py
│       └── load_clickhouse.py
│
├── sql/
│   ├── 01_*.sql
│   ├── 02_*.sql
│   ├── 03_flow_state_analysis.sql
│   ├── 04_*.sql
│   ├── 05_*.sql
│   ├── 06_dashboard_summary.sql
│   ├── 07_*.sql
│   └── 08_*.sql
│
├── docs/
│   ├── analytics_validation.md
│   └── images/
│       └── cognistream_dashboard.png
│
├── README.md
└── .gitignore
```

*Keep the repository structure synchronized with your actual project files. Add the Power BI `.pbix` file or additional documentation paths if they exist in your repository.*

## ⚙️ Getting Started

### Prerequisites

- Python 3.10 or a compatible version for the project dependencies.
- ClickHouse account and database access.
- Power BI Desktop.
- Git.
- Visual Studio Code.
- Required Python packages.

### 1. Clone the Repository

```bash
git clone https://github.com/PournamiManthodi/CogniStream_developer_analytics.git
```

### 2. Navigate to the Project

```bash
cd CogniStream_developer_analytics
```

### 3. Install Required Dependencies

```bash
pip install pandas polars numpy matplotlib clickhouse-connect python-dotenv
```

### 4. Prepare the Data

Run the Python processing scripts:

```bash
python src/processing/inspect_datasets.py

python src/processing/clean_datasets.py

python src/processing/prepare_unified_events.py

python src/processing/validate_unified_events.py
```

### 5. Configure ClickHouse

Create a `.env` file in the project root and configure the ClickHouse connection credentials.

Keep database credentials private. Do not commit `.env` to GitHub.

### 6. Load Data into ClickHouse

```bash
python src/processing/load_clickhouse.py
```

### 7. Execute SQL Analytics

Execute the SQL scripts in the `sql/` directory using your ClickHouse SQL environment.

These queries support daily activity analysis, platform usage, context-switching analysis, candidate focus metrics, and dashboard summary preparation.

### 8. Open the Power BI Dashboard

Open your completed Power BI report in Microsoft Power BI Desktop.

If the dashboard uses a local CSV or database connection, configure the data source settings for your environment.

## 📌 Key Project Outcomes

- Processed 299,924 developer activity records.
- Integrated data from three different activity sources.
- Created a unified dataset containing 13 attributes.
- Removed 76 duplicate records during data cleaning.
- Performed data quality validation.
- Integrated processed data with ClickHouse.
- Developed SQL-based developer activity analytics.
- Analyzed platform usage and workflow patterns.
- Prepared dashboard-ready analytical data.
- Developed an interactive Power BI dashboard.

## 💡 Project Benefits

CogniStream demonstrates how multi-source developer activity data can be transformed into structured analytics.

Potential applications include:

- Understanding developer activity patterns.
- Comparing usage across development platforms.
- Exploring coding activity and recorded duration.
- Identifying transitions between development and collaboration tools.
- Supporting workflow analysis through interactive visualizations.

## 🚀 Future Enhancements

- Enhance developer workflow analytics.
- Improve candidate focus-session detection.
- Extend dashboard metrics and drill-down analysis.
- Automate data ingestion and refresh workflows.
- Explore predictive analytics for developer activity patterns.
- Improve analytical performance and reporting capabilities.

## 👩‍💻 Author

**Pournami Manthodi**

Aspiring Data Analyst | Data Analytics & Data Science

- **GitHub:** [PournamiManthodi](https://github.com/PournamiManthodi)
- **LinkedIn:** [Connect with me](https://www.linkedin.com/in/pournamimanthodi/)

## ⭐ Acknowledgements

This project was developed as part of a hands-on data analytics learning journey, focusing on data engineering concepts, database analytics, workflow analysis, and business intelligence.

If you find this project useful, feel free to explore the repository and share your feedback.

---

*CogniStream transforms developer activity data into meaningful analytics to explore coding behavior, platform usage, and development workflows.*
