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

### 1. Data inspection and initial assessment
Before cleaning:
- `df.head()` to preview the records
- `df.info()` to check column data types
- `df.shape` to check the size of the dataset
- `df.isnull().sum()` to find missing values
- `unique()` on each text column to find inconsistent spellings and formats

### 2. Cleaning and standardization

**Age**
- Removed extra spaces with `strip()` and the word "years" (e.g. `18 years` → `18`).
- Converted the values to numbers with `pd.to_numeric()`.
- Used the nullable `Int64` type, so missing ages stay missing instead of becoming 0.
- Left the 5 missing ages as missing rather than filling them in.

**Diagnosis**
- Created a new `Diagnosis_Clean` column and kept the original `Diagnosis` column unchanged.
- Standardized spacing and letter case.
- Corrected misspellings, for example:
  - Tendinopthy → Tendinopathy
  - ACL Injry → ACL Injury
  - Ankle Sprian → Ankle Sprain
  - Rotator Cuff Teer → Rotator Cuff Tear
- Unified the separators between multiple diagnoses (`,` `/` `&`) to `+`.
- Standardized the spelling of "ACL" and "Injury".

**Diagnosis categorization**

Created `Diagnosis_Category` to group diagnoses by body region:

| Original diagnoses | Category |
|---|---|
| ACL Injury, Meniscus Injury, Knee Arthritis, Patellar Tendinopathy | Knee problems |
| Rotator Cuff Tear, Shoulder Impingement, Supraspinatus Tendinopathy | Shoulder problems |
| Low Back Pain, Cervical Pain, Lumbar Muscle Strain, Neck Muscle Strain | Spine problems |
| Hamstring Injury, Groin Injury | Muscle injuries |
| Ankle Sprain, Achilles Tendinopathy, Plantar Fasciopathy | Ankle/Foot problems |

- Any diagnosis not in the mapping is labelled **Other**.
- A patient with two diagnoses from different categories keeps both categories (e.g. *Muscle injuries + Spine problems*), with no duplicates.

**Therapist**
- Standardized spacing and letter case.
- Unified the doctors' names, e.g. adding the period after "Dr." (`Dr Sara Maged` → `Dr. Sara Maged`).
- Kept therapist names as consistent categories for analysis.

**Additional devices**
- Standardized letter case and spacing.
- Unified `Shock Wave` → `Shockwave`.
- Converted `None` and missing values to `No device`, and unified `No Device` → `No device`.

**Drop-off reasons**
- Created a new `Drop_Reason_Clean` column.
- Standardized spelling and spacing.
- Merged similar reasons, for example:
  - Long Waiting → Waiting Time
  - Too Expensive → Cost
  - Personal → Personal Reasons
  - Pain During Treatment → Pain
  - Lack Of Privacy → Privacy

Then created `Drop_Reason_Category` to group the reasons:

| Category | Included reasons |
|---|---|
| Scheduling Issues | Scheduling, Work Schedule |
| Clinical Issues | Pain, No Progress |
| Privacy Issues | Privacy |
| Service Issues | Waiting Time |
| Financial Issues | Cost |
| Personal/Transportation | Personal Reasons, Transportation |
| Improved/Completed | Improved |

### 3. Date handling
- Removed extra spaces from the dates.
- The raw data mixed four formats: ISO (`2025-04-26`), month-first with dashes (`04-26-2025`), day-first with slashes (`26/07/2025`) and day-month name (`22-Aug-2025`).
- The first version used `pd.to_datetime(format='mixed', errors='coerce')`. This read the slash dates as month-first and silently swapped day and month for 5 records (e.g. `12/03/2025` became 3 December instead of 12 March).
- The final version parses each format explicitly, so every slash date is read as day-first.

### 4. Derived metrics
- **Attendance Rate** = Attended ÷ Planned sessions × 100
- **Actual Revenue** = Attended sessions × (Cost per session + Device cost)
- **Potential Revenue** = Planned sessions × (Cost per session + Device cost)
- **Revenue Lost** = Potential − Actual

### 5. Validation checks
- No duplicate patient IDs
- Attended sessions ≤ Planned sessions
- Missed sessions = Planned − Attended
- Revenue Lost ≥ 0 and Actual Revenue ≤ Potential Revenue
- Patient ratings compared between low-attendance (≤50%) and other patients

## Dashboard (Power BI)
File: `final_powerbi.pbix`

Six pages, each answering one question:

**1. Overview: how is the clinic doing overall?**
Headline KPIs, attendance trend, discharge reasons, revenue by therapist. *(Shown at the top of this page.)*

**2. Patients: who misses sessions?**
Attendance by age group, ratings, low-attendance patients.

![Patients](screenshots/patients.png)

**3. Therapists: how do therapists compare?**
Patient load, ratings, drop-off reasons by therapist.

![Therapists](screenshots/therapists.png)

**4. Diagnosis: which conditions bring the most patients and missed sessions?**
Patients, attendance and missed sessions by diagnosis category.

![Diagnosis](screenshots/diagnosis.png)

**5. Revenue: how much revenue is realised, and where is it lost?**
Actual vs. potential revenue, revenue by therapist, diagnosis and device.

![Revenue](screenshots/revenue.png)

**6. Drop-off: why do patients stop coming, and what does it cost?**
Drop-off reasons, lost revenue by reason, drop-off rate by therapist.

![Drop off](screenshots/dropoff.png)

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
