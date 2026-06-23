📊 Project Overview

This project provides a comprehensive analysis of bank loan performance, borrower behavior, and lending risk. By leveraging historical loan application data, the goal is to identify repayment trends, monitor loan portfolio health, and support data-driven decision-making for financial institutions. The interactive dashboard enables stakeholders to evaluate loan quality, funding patterns, and default risks efficiently.

🎯 Key Objectives

Loan Performance Analysis: Evaluate loan application, funding, and repayment trends to understand portfolio performance.

Risk Assessment: Differentiate between good and bad loans to identify potential default risks and borrower characteristics.

KPI Monitoring: Track key metrics such as total applications, funded amount, total payments received, average interest rate, and debt-to-income (DTI) ratio.

Business Insights: Analyze loan distribution across states, grades, terms, and purposes to support lending strategies and risk management.

🏗️ Data Architecture & Workflow

The project follows a structured analytics workflow from raw data processing to interactive visualization.

Data Collection
Sourced from a historical bank loan dataset (CSV format).
Contains borrower details, loan information, repayment status, and financial attributes.
Data Preprocessing
Imported CSV data into MySQL.
Converted non-standard date formats using SQL functions.
Corrected inconsistent data types and cleaned records.
Prepared data for reporting and analysis.
Data Analysis
Used SQL queries to calculate business KPIs.
Segmented loans by status, grade, state, purpose, and term.
Validated analytical results using Python and MySQL connectivity.
Visualization
Built an interactive Power BI dashboard.
Designed KPI cards, trend charts, maps, and breakdown analyses.
Added dynamic filters for grade, term, purpose, and month selection.
🛠️ Tech Stack

Language: Python (Pandas, PyMySQL)

Database: MySQL

Visualization: Power BI

Analysis: SQL, Exploratory Data Analysis (EDA)

Environment: Jupyter Notebook / VS Code

Data Source: CSV Dataset

📈 Key Insights
Debt Consolidation is the most frequently selected loan purpose.
Grade A borrowers exhibit the lowest default rates.
36-month loans demonstrate higher repayment completion rates than longer-term loans.
California and Texas account for the highest loan application volumes.
Good loans contribute the majority of total applications, funding, and repayments.
📊 Dashboard Features
KPI Cards (Applications, Funded Amount, Amount Received, Interest Rate, DTI)
Loan Status Analysis (Fully Paid, Current, Charged Off)
Monthly Loan Trends
State-wise Performance Analysis
Loan Purpose Breakdown
Grade-wise and Term-wise Analysis
Interactive Slicers and Filters for deeper exploration.
🚀 Business Impact

This dashboard helps:

Monitor loan portfolio performance.
Identify high-risk borrowers and default patterns.
Improve lending decisions and risk management.
Optimize loan approval strategies.
Support executives with real-time financial insights.
