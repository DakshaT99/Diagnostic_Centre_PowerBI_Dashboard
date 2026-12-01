# Diagnostic_Centre_PowerBI_Dashboard
Interactive Power BI dashboard analyzing billing data from two diagnostic centres: revenue, average bill value, repeat patients and peak weekday-hour demand.
# Objective
To turn raw billing data from two diagnostic centres into an interactive Power BI dashboard that helps management:
- Track revenue, invoice volume, average bill value and repeat-patient rate by centre, month and quarter
- Compare the performance of the two centres over time
- Identify peak demand periods by weekday and hour to support staffing and scheduling decisions
- Spot patterns in patient retention and revenue trends to inform operational planning
# Dashboard
<img width="620" height="317" alt="image" src="https://github.com/user-attachments/assets/653acf14-ca00-42c9-a999-5502fbd4b261" />
<img width="616" height="315" alt="image" src="https://github.com/user-attachments/assets/f29beb79-cc36-4a73-b191-00d9d6b06ded" />

# Data Cleaning and Preparation
Raw billing data was cleaned and transformed in Power Query before modelling:
- Removed duplicate and blank invoice records
- Standardized data types (dates, times, currency and numeric fields)
- Handled missing and inconsistent values (e.g. centre names, patient IDs)
- Split date and time fields to create weekday and hour columns for the heatmaps
- Created a Calendar table for month, quarter and weekday analysis
- Linked Billing, Calendar, Centres and Slot_Master tables through a star-schema data model
- Validated totals (revenue, invoice count, unique patients) against the source data
