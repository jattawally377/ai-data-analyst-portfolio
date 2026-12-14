# Week 1: NHS waiting list analysis

Uptrail AI Data Analyst Internship Programme, Week 1. `NHS_Project_1.ipynb`

- **Question:** a manager said waiting times had "spiked". Where, and by how much?
- **Data:** `patient_referrals.csv`, 1,000 referrals with 10 columns, supplied by the programme (not included).
- **Data quality (notebook outputs):** 3 referrals with future dates, 2 negative waits, 90 missing priority flags.
- **Findings:** 339 of 1,000 patients (33.9 percent) were not seen within 18 weeks (notebook output). Orthopaedics had the longest median wait overall, 145 days (notebook output). Comparing the last two six month windows, Neurology's median rose 15 days to 132, Gastroenterology rose 13 days, and Orthopaedics fell 11 days [TO CONFIRM: these window figures appear in the notebook's written findings, but the comparison cell (cell 40) was saved without its output].
- **Methods:** defined "spike" before analysing, held out bad dates rather than deleting them, and compared medians rather than means.
