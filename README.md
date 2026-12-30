# Patient No-Show Analytics

An analytics project that studies why patients miss scheduled medical appointments ("no-shows"). It combines SQL, Python (pandas), statistical testing, and a Tableau dashboard to measure the no-show rate, test possible drivers (SMS reminders, patient age, rain intensity), and summarize business recommendations.

## Key Findings

Based on 49,593 appointments:

- **Overall:** 90.26% of appointments were attended and 9.74% were no-shows (4,832 appointments).
- **SMS reminders:** patients who received an SMS had a 13.80% no-show rate, versus 8.16% for those who did not. This is a correlation, not proof that SMS causes no-shows. Messages may have been sent preferentially to higher-risk patients.
- **Age:** the 27–40 age group has the highest overall no-show rate (12.03%). The age difference between attended and no-show patients is statistically significant (Mann-Whitney U).
- **Rain intensity:** a chi-square test found a statistically significant association, but the effect is negligible (Cramér's V = 0.0109).
- **Monthly trend:** the no-show rate varies considerably by month, so monthly volume should be read alongside the percentage.

## Repository Contents

| File | Description |
| --- | --- |
| `business_metrics.ipynb` | Business KPIs: overall no-show and attendance rates, SMS analysis, age-group analysis, monthly trends, and recommendations. Contains both SQL (`%%sql`) and pandas versions of each metric. |
| `Statistical_tests.ipynb` | Hypothesis tests: Mann-Whitney U (age vs. no-show), chi-square tests with Cramér's V (SMS vs. no-show, rain intensity vs. no-show), and exploratory plots. |
| `medical_appointments_dataset.csv` | Source appointment dataset (one row per appointment). |
| `project.sql` | Placeholder SQL script (currently empty). |
| `Patient_no-show_analytics_dashboard.twb` | Tableau workbook for the no-show dashboard. |
| `Patient_no-show_analytics_dashboards.pdf` | Exported dashboard report. |
| `SQL codes.pdf` | SQL reference material for the project. |

## Data Model

The data is stored in a PostgreSQL database named `project`, split into three tables that join on `appointment_id` (one row per appointment in each table):

- **`patient_information`**: `appointment_id`, `gender`, `date_of_birth`, `age`, `under_12_years_old`, `over_60_years_old`, `entry_service_date`, `specialty`, `patient_needs_companion`, `SMS_received`, `no_show` (`yes`/`no`).
- **`time_information`**: `appointment_id`, `appointment_date`, `appointment_time`, `appointment_year`, `appointment_month`, `appointment_shift`.
- **`weather_information`**: `appointment_id`, `average_temp_day`, `average_rain_day`, `max_temp_day`, `max_rain_day`, `rainy_day_before`, `storm_day_before`, `rain_intensity`, `heat_intensity`.

The CSV also contains `city`, `icd`, and `disability` columns that the notebooks do not currently use.

## Prerequisites

- Python 3 (the notebooks were run in a local `.venv`)
- PostgreSQL running locally on port `5432`, with a database named `project` loaded with the three tables above
- Python packages: `pandas`, `sqlalchemy`, `psycopg2-binary`, `jupysql`, `numpy`, `scipy`, `matplotlib`, `seaborn`
- Tableau Desktop (optional, to open the `.twb` dashboard)

Install the Python packages with:

```bash
pip install pandas sqlalchemy psycopg2-binary jupysql numpy scipy matplotlib seaborn
```

## Getting Started

1. Create the `project` database in PostgreSQL and load the `patient_information`, `time_information`, and `weather_information` tables. Each table's `appointment_id` should match the others.
2. Update the connection string in the notebooks if your credentials or host differ from the defaults (`postgresql+psycopg2://<user>:<password>@localhost:5432/project`).
3. Open `business_metrics.ipynb` in Jupyter or PyCharm and run all cells to reproduce the KPIs and charts.
4. Open `Statistical_tests.ipynb` and run it to reproduce the hypothesis tests.
5. Open `Patient_no-show_analytics_dashboard.twb` in Tableau to explore the dashboard.

## Notes

- Notebook narrative text is written in Azerbaijani. Code comments and variable names are in English.
- The notebooks currently contain database credentials in plain text. Move them to environment variables before sharing or committing the project.
- Correlations in this project do not establish causation. In particular, the SMS result may reflect how reminders were targeted.
