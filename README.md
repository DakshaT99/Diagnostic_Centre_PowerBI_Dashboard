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

# Data Analysis
Key questions the dashboard answers, and what the data shows:

**1. How much revenue is generated, and from how many patients?**
- ~₹7.9 lakh total revenue from 606 invoices and 241 unique patients
- Average bill value of ~₹1.3K
- 31.54% of patients are repeat patients, which works as a retention indicator

**2. Which days drive the business?**
- Saturday is the busiest day, with ~₹1.82 lakh revenue (~23% of total) and 127 invoices
- Saturday, Friday and Tuesday together generate ~58% of revenue
- Sunday has almost no activity (1 invoice)

**3. Which hours are the peak?**
- 9 AM to 1 PM brings in ~66% of total revenue
- Invoice volume peaks between 11 AM and 12 PM (94-96 invoices per hour)
- 1 PM is the highest-revenue hour (~₹1.24 lakh) even though it has fewer invoices than 11 AM-12 PM, which suggests larger bills at that time
- Demand drops after 2 PM and is minimal after 5 PM

**4. How do the two centres compare?**
- Monthly revenue and average bill value tracked side by side for Dar Al Shifa and Saifee Diagnostic (May to Oct 2026)
- Average bill value ranges from roughly ₹900 to ₹1,700 across months, showing a mix or pricing shift worth investigating

**Implications**
- Staff and sample-collection capacity can be concentrated in the 9 AM to 1 PM window, especially on Saturdays
- Afternoon and Sunday slots are underused, so they are candidates for promotions, home collection or reduced staffing
- A 31.5% repeat rate leaves room for retention efforts such as follow-up reminders or health-check packages

# Key Power BI Functions & Techniques Used

**DAX measures**
- `SUM`, `COUNTROWS`, `DISTINCTCOUNT`: total revenue, total invoices and unique patients
- `DIVIDE`: average bill value (revenue ÷ invoices) with safe divide-by-zero handling
- `CALCULATE` with `FILTER`: repeat-patient count and filtered measures
- `VAR` / `RETURN`: readable multi-step measures, such as repeat-patient %
- `COUNTROWS(FILTER(...))`: patients with more than one visit
- `FORMAT`, `HOUR`, `WEEKDAY`: weekday and hour fields for the heatmaps

**Power Query**
- Removing duplicates and blanks, fixing data types
- Splitting date and time columns
- Standardizing centre names
- Creating weekday and hour columns

**Data modelling**
- Star schema linking Billing, Calendar, Centres and Slot_Master tables
- One-to-many relationships on date, centre and time slot
- Calendar table for month, quarter and weekday analysis

**Visualization techniques**
- KPI cards, clustered column and line charts
- Matrix visuals as weekday-by-hour heatmaps
- Conditional formatting to highlight peak slots
- Slicers for centre, month and quarter
- Custom theme and background for a consistent layout

# Visual Charts
- **KPI cards:** revenue, average bill value, invoices, unique patients, repeat patient %
- **Clustered column chart:** monthly revenue by centre
- **Line chart:** average bill value trend by centre
- **Matrix heatmaps:** revenue and invoices by weekday and hour, to spot peak slots
- **Slicers:** centre, month and quarter for interactive filtering

# Conclusion
The dashboard turned raw billing data from two diagnostic centres into a clear view of revenue, patient behaviour and demand patterns.

- **Performance:** ~₹7.9 lakh revenue from 606 invoices and 241 unique patients, with an average bill value of ~₹1.3K
- **Retention:** a 31.54% repeat-patient rate shows a solid base of returning patients, with room to grow through follow-ups and health-check packages
- **Demand pattern:** revenue and footfall are concentrated on Saturdays and between 9 AM and 1 PM, while afternoons and Sundays are underused
- **Recommendations:**
  - Align staffing and sample-collection capacity with the 9 AM to 1 PM peak
  - Use promotions, home collection or reduced staffing to handle low-demand slots
  - Introduce retention initiatives such as reminders and packages to lift the repeat-patient rate

Overall, the dashboard gives management a single, filterable view to monitor performance by centre, month and quarter and to support data-driven scheduling and operational decisions.
