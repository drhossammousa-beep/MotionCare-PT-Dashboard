# MotionCare PT Clinic: Clinical & Financial Performance Dashboard (2025)

An end-to-end data analysis project on one year of patient data from a physical therapy clinic: cleaning messy records in Python, then building a 6-page Power BI dashboard that tracks attendance, drop-offs, therapist performance and revenue.

> **Note:** The dataset is **synthetic** (generated for portfolio purposes), not real patient data. MotionCare and all patient and therapist names are fictional.

![Overview](screenshots/overview.png)

## Business questions
1. How consistently do patients attend their planned treatment sessions?
2. Why do patients stop treatment early, and how much revenue does that cost the clinic?
3. How do therapists compare on attendance, patient rating and drop-offs?
4. Which diagnoses and add-on devices drive the most revenue?

## Data
- Synthetic dataset: 320 patients, one row per patient, with 13 raw columns: age, diagnosis, therapist, planned and attended sessions, drop-off reason, session cost, add-on device, patient rating (1–5) and treatment start date.
- Raw file: `data/PT_Clinic_Annual_320_Final.csv`
- Cleaned file: `data/PT_Clinic_Cleaned.csv`

## Cleaning (Python / pandas)
Script: `PT_Clinic_Cleaning.py` (run from the repository root)
- **Age:** stripped text such as "18 years" and converted to integer. 5 missing ages were left as missing.
- **Diagnosis:** fixed misspellings (e.g. *Tendinopthy*, *ACL injry*, *Ankle sprian*), unified separators (`,` `/` `&` `+`) for patients with two diagnoses, and grouped diagnoses into body-region categories.
- **Therapist, device and drop-off reason:** standardized case, spacing and synonyms (e.g. *Long waiting* → *Waiting Time*, *Too expensive* → *Cost*), then grouped reasons into categories.
- **Dates:** the raw data mixed four formats. Dashes were month-first (`04-26-2025`), slashes were day-first (`26/07/2025`). Each format is parsed explicitly, because automatic parsing silently swapped day and month for 5 records.
- **Derived metrics:** Attendance Rate, Actual Revenue, Potential Revenue and Revenue Lost.
- **Validation checks:** attended ≤ planned, missed = planned − attended, revenue lost ≥ 0, and no duplicate patient IDs.

## Dashboard (Power BI)
File: `final_powerbi.pbix`

| Page | Focus |
|---|---|
| Overview | Headline KPIs, attendance trend, discharge reasons, revenue by therapist |
| Patients | Attendance by age group, ratings, low-attendance patients |
| Therapists | Patient load, ratings, drop-off reasons by therapist |
| Diagnosis | Patients, attendance and missed sessions by diagnosis category |
| Revenue | Actual vs. potential revenue, revenue by therapist, diagnosis and device |
| Drop off | Drop-off reasons, lost revenue by reason, drop-off rate by therapist |

<details>
<summary>Screenshots of all pages</summary>

![Patients](screenshots/patients.png)
![Therapists](screenshots/therapists.png)
![Diagnosis](screenshots/diagnosis.png)
![Revenue](screenshots/revenue.png)
![Drop off](screenshots/dropoff.png)

</details>

## Key findings
- **Attendance:** patients attended **70.3%** of their planned sessions on average.
- **Revenue:** actual revenue was **2.20M** against a potential of **3.17M**. Of the 0.96M gap, **588K** came from patients who dropped out. The rest came from patients discharged early because they had already improved, which is not counted as a loss.
- **Drop-off reasons:** excluding improved patients, *Clinical issues* (pain, no progress) was the largest category of reasons, and *Privacy* was the most common single reason (31 patients).
- **Ratings and attendance:** patients who attended ≤50% of their sessions gave an average rating of **1.75 / 5**, compared with **4.13** for everyone else. This is a correlation: the data cannot show whether a poor experience caused the drop-off or the reverse.
- **Therapists:** average attendance ranged from **65%** (lowest) to **75%** (highest) across therapists.

## Known limitations
The figures under *Key findings* are calculated at patient level from the cleaned data. Some dashboard visuals differ from them:
- **Double-counting:** several visuals aggregate from a diagnosis-level table, where the 6 patients with two diagnosis categories appear twice. Those visuals are overstated by about 2–3%:

  | Metric | Dashboard | Patient-level (correct) |
  |---|---|---|
  | Actual revenue (Revenue page, gauge) | 2.26M | 2.20M |
  | Achievable revenue (Potential card, gauge max) | 2.85M | 2.79M |
  | Revenue lost from drop-offs (Revenue page) | 594K | 588K |
  | Attended sessions (Drop-off page) | 3,334 | 3,265 |

- **Revenue Lost on the Therapists and Revenue pages** still includes patients discharged as "Improved". The Overview card uses the corrected definition (588K).
- **The drop-off reason card** shows the first reason alphabetically ("Cost"), not the most common. The most common reason is Privacy (31 patients).
- 14 patients attended all planned sessions but have a non-"Improved" drop-off reason recorded. They were kept as recorded.
- Monthly trends are based on 16–38 patients per month, so month-to-month changes are likely noise.

## Lessons learned
- **Check the grain of a table before summing from it.** A table with one row per diagnosis double-counts revenue for patients with two diagnoses.
- **Define each KPI before charting it.** "Revenue lost" first included patients who finished early because they improved, which is a clinical success, not a loss.
- **Never trust automatic date parsing on mixed formats.** It produced no errors and still swapped day and month.

## Tools
Python (pandas) · Power BI (DAX, Power Query)
