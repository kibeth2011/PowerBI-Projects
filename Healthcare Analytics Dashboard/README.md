# Healthcare Analytics Dashboard | Power BI

## Project Overview
This project presents a Healthcare Analytics Dashboard developed using Microsoft Power BI to examine hospital admissions, patient demographics, medical conditions, billing patterns and hospital operations.

The analysis uses a synthetic healthcare dataset containing 55,500 admission records spanning five years, from May 2019 to May 2024. The objective is to transform the available data into meaningful insights that can help hospital administrators, finance teams and operational managers understand service demand, assess billing patterns and evaluate key operational indicators.

The dashboard is organised into three pages: Executive Overview, Patient Demographics and Medical Conditions, and Hospital Operations and Billing Analysis.

## Business Questions
The analysis was guided by the following business questions.

### Page 1: Executive Overview
1. How many admissions were recorded across the hospitals?
2. How did admissions and total billing change over time?
3. Which insurance providers accounted for the largest share of recorded billing?
4. Which hospitals recorded the highest total billing?
5. Which doctors handled the highest number of admissions?
6. How were admissions distributed across admission types?

### Page 2: Patient Demographics and Medical Conditions
1. How were admissions distributed across different age groups?
2. What was the gender distribution of recorded admissions?
3. Which blood types were most common in the dataset?
4. Which medical conditions accounted for the highest number of admissions?
5. What was the average age of admitted patients?

### Page 3: Hospital Operations and Billing Analysis
1. What was the average length of stay across the recorded admissions?
2. How did average billing vary across hospitals?
3. Which medical conditions were associated with longer average stays?
4. How did average billing relate to length of stay across medical conditions and admission types?
5. How was total billing distributed across hospitals and insurance providers?

## Dataset
<a href="https://www.kaggle.com/datasets/prasad22/healthcare-dataset?resource=download">Kaggle Healthcare Dataset</a> 
or
<a href="https://github.com/kibeth2011/PowerBI-Projects/tree/main/Healthcare%20Analytics%20Dashboard/Dataset/healthcare_dataset.csv">Download</a>

The dataset is synthetic. It does not represent actual hospital records or the performance of real healthcare institutions.

## Tools and Technologies
- Microsoft Power BI Desktop: Dashboard development and data visualisation.
- Power Query: Data cleaning and transformation.
- DAX: Calculated measures, time-based analysis and analytical calculations.
- Microsoft Excel: Initial data inspection.
- GitHub: Project documentation and portfolio publication.

## Data Preparation and Transformation
Data preparation was carried out in Power Query and Power BI to make the dataset suitable for analysis.
The preparation process included:
- Reviewing the dataset structure, data types and available fields.
- Checking data quality and identifying missing or inconsistent values.
- Converting admission and discharge dates into appropriate date formats.
- Creating a date table to support monthly and year-based analysis.
- Creating age groups to examine the distribution of admissions by age.
- Calculating length of stay using admission and discharge dates.
- Creating DAX measures for admissions, billing, operations, and patients indicators.

## Data Modelling
A date dimension table, DimDate, was created to support time-based analysis.

The date table was connected to the main healthcare dataset through the Date of Admission field using a one-to-many relationship.

A dedicated Measures table was also created to organise the DAX calculations used throughout the report.

## Dashboard Overview
The report contains three interactive pages, each focusing on a different aspect of healthcare activity.
### Page 1: Executive Overview
This page provides a high-level view of hospital activity and financial performance.
![Reload Image](https://github.com/kibeth2011/PowerBI-Projects/blob/main/Healthcare%20Analytics%20Dashboard/Dashboards/Overview.PNG)

### Page 2: Patient Demographics and Medical Conditions
This page examines the demographic composition of recorded admissions and the distribution of medical conditions.
![Reload Image](https://github.com/kibeth2011/PowerBI-Projects/blob/main/Healthcare%20Analytics%20Dashboard/Dashboards/Patients.PNG)

### Page 3: Hospital Operations and Billing Analysis
This page focuses on billing patterns, hospital comparisons and length-of-stay analysis.
![Reload Image](https://github.com/kibeth2011/PowerBI-Projects/blob/main/Healthcare%20Analytics%20Dashboard/Dashboards/Operations.PNG)

## Key Findings and Business Implications
1. Hospital Admissions: The hospitals recorded 55,500 admissions during the period covered by the dataset. Management can use this volume as a baseline when reviewing service demand, staffing levels and hospital capacity.
2. Insurance Billing: Cigna insurance provider recorded the highest billing at $0.29 billion. Finance teams should prioritise monitoring billing submissions and outstanding accounts associated with this provider.
3. Hospital Performance: Johnson PLC hospital recorded the highest total billing among the top 5 hospitals, amounting to $1.08 million. The management should examine the factors behind this performance, including admission volumes and average billing per admission.
4. Doctor Workload: Dr. Michael Smith handled the highest number of recorded admissions, at 27. Hospital administrators should review workload distribution to ensure adequate staffing and balanced allocation of responsibilities.
5. Admission Patterns: Admissions were evenly split across Elective, Urgent and Emergency, at about 33% each. The management should consider this demand pattern when planning staff availability and allocating hospital resources.
6. Patient Demographics: Patients aged above 60 years accounted for the largest share of admissions, at 38.1%. Healthcare planners should consider this age distribution when reviewing services and resource allocation.
7. Medical Conditions: Patients with Arthritis tops admissions at 9,308. Hospital management should review whether current staffing, medication and treatment capacity adequately address the demand associated with this condition.
8. Average Length of Stay: Patients stayed an average of 16 days. Management should use this as a baseline when reviewing discharge processes, bed utilisation and inpatient capacity.
9. Daily Billing: Average billing per recorded hospital stay day was $1.65k. Finance teams can use this measure alongside total billing and length of stay when reviewing billing patterns, while distinguishing recorded charges from actual collections.

## Business Recommendations
The findings can support further management reviews in the following areas:
- Capacity planning: Use admission volumes and admission types to inform staffing and service-capacity reviews.
- Financial monitoring: Monitor billing distribution across hospitals and insurance providers, with particular attention to reconciliation.
- Workload management: Review admission distribution across doctors when assessing workload and staffing arrangements.
- Patient flow: Use length-of-stay analysis to identify areas that may warrant further investigation into discharge processes and bed utilisation.
- Service planning: Consider the age and medical-condition distribution when reviewing service and resource requirements.

## Limitations and Analytical Considerations
The following limitations were considered when interpreting the results:
- The dataset is synthetic and does not represent actual hospital operations.
- Each row represents an admission record, not necessarily a unique patient.
- Patient names are used as a proxy for distinct patients because no dedicated patient ID is provided.
- Billing Amount represents recorded billing, not confirmed cash collections or realised revenue.
- The dataset does not include detailed information on staffing levels, bed occupancy, treatment costs or outstanding insurance claims.
- Test Results do not provide sufficient information to assess patient recovery, treatment effectiveness or clinical outcomes.
- Relationships between billing and length of stay should not be interpreted as evidence of causation.

## Conclusion
The Healthcare Analytics Dashboard brings together hospital admission, patient demographic, medical condition, billing and operational data into a single interactive reporting solution.

The analysis provides an overview of admission patterns, highlights differences in billing across hospitals and insurance providers, and examines length of stay across medical conditions. These insights provide a basis for reviewing service demand, financial performance and operational activities.

The project demonstrates the application of Microsoft Power BI in transforming raw data into actionable information through data cleaning, data modelling, DAX calculations and interactive visualisation.

# Author

Kibet Hillary

BSc Applied Statistics, with IT (Second Class Honours, Upper Division)

Data Analyst

Email: kibeth2011@gmail.com

<a href="https://github.com/kibeth2011">GitHub</a>

<a href="https://www.linkedin.com/in/kibet-hillary-4654507b/">LinkedIn</a>
