# Hospital Patient Data Analysis (Python)

In this project, I used Python and PostgreSQL to clean hospital visit data, check 30-day return visits, find busy admission hours, and compare insurance payment rates.

## What is inside

- `01_data_cleaning/01_clinical_data_cleaning.ipynb`: Connects to PostgreSQL, filters down to 1,838 inpatient stays, removes 120 overlapping stay records, checks 30-day returns, and saves the clean 1,718-row CSV file.
- `02_eda_visualizations/02_visual_clinical_eda.ipynb`: Reads `clean_inpatient_readmissions.csv` for the 30-day return chart, pulls hourly/payer metrics from PostgreSQL, builds 3 charts in Matplotlib/Seaborn, and exports summary CSV files.
- `data/processed/`: Clean CSV outputs (`clean_inpatient_readmissions.csv`, `hourly_admissions_summary.csv`, `payer_reimbursement_summary.csv`).
- `reports/figures/`: Saved PNG charts (`01_readmission_breakdown.png`, `02_hourly_admission_peaks.png`, `03_payer_reimbursement_scorecard.png`).

## Main things I found

- **Overlapping stay records:** When sorting inpatient visits by date using `.shift()`, 120 rows showed negative gaps (like `-1.01 days`) because two stays for the same patient started at the same time. Removing those 120 overlapping rows left 1,718 valid inpatient stays.
- **30-day return visits:** Out of 1,718 non-overlapping stays, 591 had another inpatient-labeled encounter within 30 days (**34.4%**). *(Note: 513 of these 591 rows have blank `reason_description` and 39 are routine breast cancer screenings/follow-ups labeled as `inpatient` in Synthea.)*
- **Busy admission hours:** Inpatient admissions peak in the evening at **8:00 PM (176 stays)** and **12:00 AM (163 stays)**, which helps show when evening nurse shifts are busiest.
- **Insurance payments:** **Anthem** paid the highest share of bills (**76.7%**), while **Blue Cross Blue Shield** paid only **51.2%**.

## How I ran it

1. Install dependencies from `requirements.txt` (`pip install -r requirements.txt`).
2. Connected to my local PostgreSQL database (`healthcare_db`) using SQLAlchemy and Pandas (`DB_PASSWORD` read from environment variable).
3. Ran `01_clinical_data_cleaning.ipynb` first (which exports `clean_inpatient_readmissions.csv`), then `02_visual_clinical_eda.ipynb`.

Libraries used: `pandas`, `numpy`, `sqlalchemy`, `psycopg2-binary`, `matplotlib`, `seaborn`.
