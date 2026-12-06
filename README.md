# Place Laurier: due-diligence EDA for Marché Nordique Capital

Sprint 1, course 420-977-VA. Author: Samah Sayed. Date: 5 December 2026.

An analysis of the Place Laurier marketplace for an investment committee: a data quality audit with a cleaning log, an order fact table, exploratory analysis, 20 board questions (each with a method, code, one chart and a short answer), and a final section with recommendations, data to collect and limitations. A one-page executive summary is included.

## Files

| File | What it is |
|---|---|
| `notebooks/00_student_template.ipynb` | The analysis notebook (run it top to bottom) |
| `src/data_access.py` | Helper functions `load_tables()` and `sql()` used by the notebook |
| `sql/schema.sql` | Table definitions for the Postgres (Neon) schema `laurier_raw` |
| `Place Laurier executive summary.pdf` / `.docx` | One-page summary for the committee |
| `requirements.txt` | Python packages |
| `.env.example` | Template for the database connection (no real credentials) |

## How to run

1. Install Python 3.10 or newer, then install the packages:
   ```
   pip install -r requirements.txt
   ```
2. Get the data. The customer data is **not** included in this repository. Use one of these:
   - **Postgres:** copy `.env.example` to `.env` and put your own connection string in `DATABASE_URL`. The notebook then reads the tables from the schema `laurier_raw`.
   - **CSV files:** place the seven CSV files in the folder expected by `src/data_access.py` (see that file).
3. Open the notebook and choose **Kernel, Restart and Run All**. It should finish without errors.

## Notes

- All results in the notebook come from printed outputs of the code; the executive summary uses the same numbers.
- The data was audited and cleaned before any analysis. The cleaning log (13 issues) and the effect of cleaning on GMV are in Section 2.
- Parts of the code and text were suggested by Claude (an AI assistant). Each such cell is marked "AI-assisted (Claude)", and every number was checked against the printed output.
