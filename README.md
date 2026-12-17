# MEDCARE-HOSPITAL-ANALYTICS

## Project Overview

MedCare is a five-page Power BI dashboard that turns 2,500 hospital visit records into a clear view of patient volume, diagnosis mix, insurance coverage and treatment cost for a multi-department healthcare provider in Nigeria. The records span 2 January 2024 to 26 September 2026.
The data covers 2,500 registered patients, of whom 1,576 (63%) visited at least once. Together they made 2,500 visits across 8 clinical departments and 23 diagnoses, with a total treatment cost of NGN 97.14 million.
The report is built for hospital management, finance and clinical leads who need to answer routine operating questions without writing queries: where demand is concentrated, what it costs, who pays, and how it is changing.

|ITEM               |DETAIL                                                                                                |
|-------------------|------------------------------------------------------------------------------------------------------|
|Project name       |MedCare Hospital Analytics                                                                            |
|Reporting period   |2 Jan 2024 – 26 Sep 2026                                                                              |
|Scope              |2,500 visits, 2,500 registered patients, 8 departments, 23 diagnoses                                  |
|Currency           |Nigerian naira (NGN), nominal values                                                                  |
|Deliverables       |Power BI report with 5 pages and 15 DAX measures                                                      |
|Pages              |Overview, Hospital Visit Analysis, Diagnosis Analysis, Insurance Analysis, Treatment Cost Analysis    |    

## Business Problems

The hospital holds visit, patient and billing data but has no single view of how demand, cost and insurance interact. Five problems follow from that gap.
- Unclear demand pattern: Management cannot see which departments, diagnoses, visit types and periods carry the workload, which makes staffing and capacity decisions reactive.
- Limited cost visibility: Treatment cost is not tracked by department, diagnosis or patient, so it is hard to tell where spending concentrates or whether it is growing.
- Unknown insurance exposure: The hospital does not know what share of its visiting patients are covered by NHIA or private insurance and how many pay out of pocket, which affects revenue risk.
- Weak patient-level insight: There is no measure of repeat visits, patients who register but never return, or the age and location profile of the patient base.
- No consistent growth measure: Without a standard year-on-year comparison, leaders cannot tell whether activity and cost are rising, flat or falling.

## Project Objectives

The project aims to give decision-makers one interactive report that answers the five problems above, using a clean data model and a small set of reusable DAX measures.
- Consolidate visit and patient records from SQL Server into a validated star-style Power BI model.
- Measure visit volume by quarter, department, diagnosis, visit type and visit status.
- Quantify total, average and per-patient treatment cost, and where it concentrates.
- Report the insured share of visiting patients (NHIA and private) against self-pay, by department.
- Profile the patient base by age, gender, city and visit frequency.
- Calculate 2024 to 2025 growth in visits and in treatment cost on a like-for-like, full-year basis.
- Deliver five navigable dashboard pages with consistent slicers, KPI cards and drill-down tables.

## Datasets

The model draws on two tables from the MedCare_HealthCare database on a local SQL Server Express instance: a visit fact table and a patient dimension. Both are loaded in Import mode.

|Table           |Role       |Row   |Columns                                                                            |
|----------------|-----------|------|-----------------------------------------------------------------------------------|
|Hospital_Visit  |Fact       |2500  |Visit_ID, Patient_ID, Visit_Date, Department, Diagnosis, Visit_Type, Visit_Status,                                            Treatment_Cost_NGN                                                                 |
|Patient         |Dimension  |2500  |Patient_ID, First_Name, Last_Name, Gender, Date_of_Birth, City, Blood_Group,                                                  Insurance_Type, Age, Age_Group                                                     |

## Tools and Technologies

The project uses the Microsoft data stack end to end, from the source database to the published-style report.

|Tool                   |Use in the project                                                                               |
|-----------------------|-------------------------------------------------------------------------------------------------|
|SQL Server Express     |Source database (MedCare_HealthCare) holding the Hospital_visit and Patient tables               |
|Power Query            |Connection to SQL Server and data-type enforcement on load                                       |
|Power BI Desktop       |Data modelling, DAX, report design and navigation                                                |
|DAX                    |Calculated columns and 15 reusable measures, stored in a dedicated Measures_Table                |
|Power BI themes and layout tools |Consistent styling, page navigation buttons, slicers, cards, charts and tables         |

## Exploratory Data Analysis

|Metric                                         |Value                                            |
|-----------------------------------------------|-------------------------------------------------|
|Total visit                                    |2500                                             |
|Registered patients / patients who visited     |2,500 / 1,576                                    |
|Total treatment cost                           |NGN 97,136,500                                   |
|Average cost per visit                         |NGN 38,855                                       |
|Average cost per visiting patient              |NGN 61,635                                       |
|Admission rate                                 |25.1%                                            |
|Insurance rate (visiting patients)             |66.4%                                            |
|Average patient age                            |46 Years                                         |

### Visit Activity

- Patients who visited averaged 1.59 visits. 911 (57.8%) came once, 665 (42.2%) came back, and the most frequent patients made 5 visits.
- Visit types are close to evenly split: Inpatient 654 (26.2%), Follow-up 633 (25.3%), Outpatient 625 (25.0%) and Emergency 588 (23.5%).
- Outcomes are also even: Follow-up Required 652 (26.1%), Referred 631 (25.2%), Admitted 627 (25.1%) and Discharged 590 (23.6%). In total 1,283 visits (51.3%) ended with a follow-up or a referral.

### Departments and Diagnoses

- Neurology is the busiest department with 342 visits (13.7%) and Orthopedics the quietest with 297 (11.9%). The spread between them is only 45 visits.
- Each department treats exactly three diagnoses. Malaria is treated in both General Medicine and Pediatrics, which is why it leads with 211 visits (8.4%), against 127 for the next diagnosis, Ear Infection.
- Tonsillitis is the least frequent diagnosis, at 88 visits (3.5%).

### Patients

- The base is balanced by gender: 1,272 female (50.9%) and 1,228 male (49.1%).
- The 65–80 band is the largest age group with 494 patients (19.8%). The other five bands each hold between 373 and 426.
- Kano has the most registered patients (284, 11.4%) and Abuja the fewest (224, 9.0%).
- Registered patients split almost equally across Private Insurance (859, 34.4%), Self-Pay (855, 34.2%) and NHIA (786, 31.4%).

### Cost

- Cost per visit runs from NGN 3,000 to NGN 74,500 and is spread across the whole range. 500 visits (20.0%) cost more than NGN 60,000.
- Average cost is close to NGN 39,000 for every department, insurance type and visit type, so cost is driven by the individual visit more than by the category.
### Time Pattern

- Quarterly visits ranged from 195 to 256. The fourth quarter is the peak in both complete years: 256 in Q4 2024 and 253 in Q4 2025.
- Friday is the busiest weekday (387 visits) and Thursday the quietest (334). Weekends account for 724 visits (29.0%).

## Data Modelling and DAX

The model is a simple star schema: one fact table (Hospital_visit) filtered by one dimension (Patient), with a separate table that holds the measures.
|Relationship                                          |Cardinality                                    |
|------------------------------------------------------|-----------------------------------------------|
|Hospital_visit[Patient_ID] to Patient[Patient_ID]     |Many to one                                    |

### Design Choices

- Dedicated measures table: Measures_Table holds all 15 measures, keeping the field list tidy.
- Variables and defensive division: Measures use VAR for readability and DIVIDE so a zero denominator returns blank instead of an error.
- Ranking pattern: The "top" measures combine ADDCOLUMNS, TOPN and MAXX to return a label and a count in one card, such as "Malaria: 211".
- Filter-safe rates: Insurance Rate and Admission Rate use KEEPFILTERS so they respect slicers instead of overriding them.
- Fixed growth window: The growth measures compare full years 2024 and 2025 using REMOVEFILTERS on Visit_Year. The incomplete 2026 is excluded by design.
- Calculated columns: Visit_Day and Visit_Year are derived from Visit_Date.

  ### DAX Measures
  
  The model contains 15 measures in Measures_Table. The reference below lists each one with its purpose and logic.
  
  |Measure                       |Purpose                     |Logic                                                        |
  |------------------------------|----------------------------|-------------------------------------------------------------|
  |Total visit                   |Visit volume                |Row count of Hospital_visit                                  |
  |Unique patients               |Patients who visited        |Distinct count of Patient_ID in Hospital_visit               |
  |Total registered patients     |Size of registered patients |Distinct count of Patient_ID in Hospital_visit               |
  |Total treatment cost          |Spend in NGN                |Sum of Treatment_Cost_NGN                                    |
  |AVG treatment cost            |Cost per visit              |Average of Treatment_Cost_NGN                                |
  |AVG cost per patient          |Cost per visiting patients  |Total Treatment Cost divided by Unique Patients              |
  |AVG age                       |Age of visiting patients    |Average age of patients with at least one visit in the                                                                       selection                                                    |
  |Admission rate                |Share of visits that end in admission|Visits with status Admitted divided by Total Visit  |
  |Insurance rate                |Insured share of visiting patients|Unique Patients on NHIA or Private Insurance divided by                                                                       Unique Patients                                       |
  |Unique diagnosis             |Diagnosis variety            |Distinct count of Diagnosis                                  |
  |Top diagnosis Visit          |Most common diagnosis and its count|Highest-count diagnosis as a text label, ties handled  |
  |Top diagnosis share          |Concentration of demand      |Visits of the top diagnosis divided by Total Visit           |
  |Top patient visit            |Most frequent patient        |Patient_ID with the most visits, with count                  |
  |Visit YoY % ('24 and '25)    |Visit growth                 |(Visits 2025 − Visits 2024) divided by Visits 2024           |
  |Treatment Cost YoY %         |Cost growth                  |(Cost 2025 − Cost 2024) divided by Cost 2024                 |

  The four measures that carry the most logic are shown below.
AVG Age =
AVERAGEX(
    FILTER(Patient, CALCULATE(COUNTROWS(Hospital_visit)) > 0),
    Patient[Age])

Insurance Rate =
DIVIDE(
    CALCULATE([Unique Patients],
        KEEPFILTERS(Patient[Insurance_Type] IN {"NHIA", "Private Insurance"})),
    [Unique Patients]) + 0

Visit YoY % ('24 and '25) =
VAR Visits2024 = CALCULATE([Total Visit], REMOVEFILTERS(Hospital_visit[Visit_Year]), Hospital_visit[Visit_Year] = 2024)
VAR Visits2025 = CALCULATE([Total Visit], REMOVEFILTERS(Hospital_visit[Visit_Year]), Hospital_visit[Visit_Year] = 2025)
RETURN DIVIDE(Visits2025 - Visits2024, Visits2024)

Top Diagnosis Visits =
VAR DiagnosisTable = ADDCOLUMNS(VALUES(Hospital_visit[Diagnosis]), "@Visits", [Total Visit])
VAR MaxVisits = MAXX(DiagnosisTable, [@Visits])
VAR TopName = MAXX(FILTER(DiagnosisTable, [@Visits] = MaxVisits), Hospital_visit[Diagnosis])
RETURN TopName & ": " & FORMAT(MaxVisits, "#,0")


  ## Dashboard Development

The report has five pages on a 3500 × 2000 canvas. Every analysis page uses the same layout: a large title and KPI cards down the left, slicers across the top, two charts in the centre and a drill-down table on the right or bottom. A navigation panel and logo on the Overview page link to the other four pages. 

### Overview

- Purpose: a one-screen summary of the hospital.
- KPI cards: Registered Patients, Total Treatment Cost (NGN), Admission Rate, Average Age.
- Visuals: visits by quarter (line chart), visits by visit status (bar chart), visits by visit type (column chart) and a city table showing visits, unique patients and cost.
- Slicers: Department, Diagnosis, Visit_Date, Visit_Type.

### Hospital Visit Analysis

- Purpose: how much activity there is, where, and who returns.
- KPI cards: Total Visits, Most Frequent Patient, Unique Patients, Visit Growth Rate ('24 and '25).
- Visuals: visits by quarter (line chart), visits by department (bar chart), visits by visit type (column chart) and a department table with unique patients, admission rate and growth.
- Slicers: Diagnosis, Patient_ID, Visit_Date, Visit_Type.

### Diagnosis Analysis

- Purpose: the disease mix and how it is moving.
- KPI cards: Total Visits, Total Unique Diagnosis, Top Diagnosis (label and count), Top Diagnosis Share.
- Visuals: visits by diagnosis (bar), visits by quarter split by diagnosis (line) and a diagnosis table with visits, admission rate and growth.
- Slicers: Department, Visit_Status, Visit_Year, Visit_Type.

### Insurance Anaysis

- Purpose: payer mix and its link to admissions.
- KPI cards: Total Visit, Unique Patients, Insurance Rate, Admission Rate.
- Visuals: insurance rate by department (column chart), visit status by insurance type (bar chart) and an insurance table with unique and registered patients, admission rate, cost and growth.
- Slicers: Department, Visit_Date, Visit_Type, Insurance_Type.

### Treatment Cost Analysis

- Purpose: how much is spent, on what, and how it is changing.
- KPI cards: Total Treatment Cost, Average Treatment Cost, Average Cost per Unique Patient, Treatment Cost Growth Rate ('24 and '25).
- Visuals: cost by department (column chart), cost by quarter (line chart) and a diagnosis table with visits, total cost and average cost.
- Slicers: Department, Diagnosis, Insurance_Type, Visit_Year.

### Keynote

The two growth cards compare 2024 with 2025 and do not change with the Visit_Year slicer, which still filters every other visual on the page.

## Key Insights

- Demand is spread evenly across departments. Neurology leads with 342 visits (13.7%) and Orthopedics trails with 297 (11.9%). No department is a bottleneck, so capacity planning can be balanced.
- Malaria is the largest single diagnosis. It accounts for 211 visits (8.4%) and NGN 8.35 million (8.6% of cost).
-  Visits and cost grew modestly in 2025. Visits rose 3.5% (916 to 948) and treatment cost rose 3.9% (NGN 35.36 million to NGN 36.72 million).
- The fourth quarter is the peak. Q4 recorded 256 visits in 2024 and 253 in 2025, against 214 to 237 in every other quarter of those years.
- Growth differs sharply by department. From 2024 to 2025, General Medicine visits rose 21.2%, Dermatology 12.4% and Endocrinology 8.8%, while Neurology fell 6.1% and ENT 5.1%. Cost followed a similar split: Dermatology +19.1% and General Medicine +17.1%, against Orthopedics −7.1% and Neurology −5.6%.
- Neurology carries the most cost, ENT the highest unit cost. Neurology spends NGN 13.16 million (13.5% of the total). ENT has the highest average cost per visit (NGN 40,553) and Pediatrics the lowest (NGN 37,337).
- Average cost is flat across categories. Cost per visit sits near NGN 39,000 for every insurance type (NGN 38,554 to NGN 39,059) and moves little across years (NGN 38,606 in 2024, NGN 38,738 in 2025).
- One in three visiting patients is uninsured. The insurance rate is 66.4% (NHIA or private), leaving 33.6% self-pay. By department it ranges from 65.2% in Neurology to 69.3% in Pediatrics.
- Admission rates vary widely by diagnosis. The overall rate is 25.1%. Thyroid Disorder is highest at 37.0% and Tonsillitis lowest at 15.9%. By department, Endocrinology is 29.3% and Cardiology 21.9%. Privately insured patients are admitted more often (26.5%) than self-pay patients (23.6%).
- Most patients visit once, and many never visit. 911 of 1,576 visiting patients (57.8%) came once, and 924 registered patients (37.0%) have no visit on record.
- Older patients drive the most use. Patients aged 65–80 made 501 visits (20.0%) and generated NGN 19.61 million (20.2%) of cost, the highest of any age band.
-  Weekends and Fridays are busy. Friday is the busiest day (387 visits) and weekends make up 724 visits (29.0%).
-  Patient origin is broad, with Kano and Jos leading. Jos has the most visits (278) and Kano the highest cost (NGN 10.83 million). Abuja is lowest on both (221 visits, NGN 8.12 million).

## Recommendations

The recommendations below follow from the insights above.
- More staff for the fourth-quarter peak: Schedule extra clinicians, beds and supplies for October to December, when monthly visits run about 13% above the rest of the year.
- Run a malaria programme: Joint General Medicine and Pediatrics protocols, community prevention and testing campaigns, and secure stock of diagnostics and treatment would address the largest single diagnosis (8.4% of visits).
- Build a follow-up and referral tracking process: With 51.3% of visits ending in follow-up or referral, schedule appointments before the patient leaves, send reminders and record whether each follow-up and referral is completed.
- Reactivate patients who have not returned: Contact the 924 registered patients with no visit and the 57.8% who visited once, using SMS reminders, health-check offers and wellness campaigns.
- Develop an older-adult care offer: Patients aged 65–80 account for the most visits and cost. Chronic-disease clinics, medication reviews and home-visit options could improve outcomes and manage repeat use.
- Match rosters to the weekly pattern: Friday and weekends carry heavy demand, so align doctors, nurses and diagnostic services to those days.
- Target regional outreach: Use the city view to defend strong areas such as Kano and Jos, and investigate access and awareness in Abuja, which has the fewest visits and lowest cost.

## Limitations

The findings are reliable as a description of this dataset, but several constraints limit how far they can be generalised or acted on without further checks.
- Incomplete 2026: Data ends on 26 September 2026, so the growth cards use 2024 against 2025 only.
- Nominal values: Costs are in nominal naira with no inflation adjustment. The data holds treatment cost only, so it says nothing about revenue, claims paid, margin or payment delays.
- Missing clinical context: There is no length of stay, outcome, readmission or doctor information, so quality of care cannot be assessed.
- Privacy: The Patient table contains names and dates of birth, which require access controls if the model is shared.

## Conclusion

The MedCare hospital analytics dashboard gives the hospital a single, consistent view of 2,500 visits and NGN 97.14 million of treatment cost, and it answers the five questions that motivated the project: where demand sits, what it costs, who pays, who the patients are, and how activity is changing.
The data shows a stable, evenly spread operation. Visits and cost grew about 3.5% to 3.9% in 2025, no department dominates, and average cost per visit is steady near NGN 39,000. The pressure points are timing and payer mix: a fourth-quarter peak about 13% above the rest of the year, one third of visiting patients paying out of pocket, and 51.3% of visits creating follow-up or referral work.
The analytical model is compact and sound. A two-table star schema, 15 focused DAX measures and a consistent five-page layout make the report easy to read and extend.
The main next steps to extend growth reporting to 2026 once the year closes, tighten data-quality rules at source, and protect patient data before wider sharing. With those in place, MedCare can move from a descriptive dashboard to a routine management tool for capacity, cost and coverage decisions.
