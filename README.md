# PowerBI-Hospital
Power BI - Problem Statement 

# 1. Project Overview 
This Power BI project is a hospital operations and financial performance dashboard built on a Synthea-generated healthcare dataset. It covers patient demographics, clinical encounters, medical procedures, insurance payers, and healthcare facility organizations. 

The dashboard targets hospital management teams and executives to answer the following questions: 
- How many patients and encounters do we handle, and how is that trending over time?
- What is our total revenue, how much does insurance cover, and what do patients pay out of pocket?
- Which encounter types, procedures, and facilities drive the most volume and cost?
- What does our patient population look like by age, gender, race, and geography?
- Which payers provide the best coverage rates and how has that changed year over year? 

# 2. Data Sources 
The model is built from five CSV files loaded via Power Query, plus two DAX-calculated tables. 

# Table | One Row Represents 

encounters | One patient visit to a healthcare facility 

procedures | One medical procedure within an encounter 

patients | One unique patient 

payers | One insurance payer / plan 

organizations | One healthcare facility 

Calendar | One calendar date - built with DAX CALENDAR() 

# encounters 

# Column | Description 

Id | Unique identifier for the encounter. Used as the primary key when linking procedures to encounters. 

START | Date and time the encounter began. Used in the Calendar relationship and to calculate duration. 

STOP | Date and time the encounter ended. Combined with START to compute Total Minutes. 

PATIENT | Foreign key linking to patients[Id]. Identifies which patient had this visit. 

ORGANIZATION | Foreign key linking to organizations[Id]. Identifies which facility the visit took place at. 

PAYER | Foreign key linking to payers[Id]. Identifies the insurance company responsible for this claim. 

ENCOUNTERCLASS | Type of visit: emergency, inpatient, outpatient, ambulatory, wellness, or urgentcare. Used to segment volume and cost by care setting. 

TOTAL_CLAIM_COST | Total amount billed for this encounter, in USD. This is the basis of all revenue measures. 

PAYER_COVERAGE | Amount the insurance payer covered, in USD. Subtracted from TOTAL_CLAIM_COST to get patient out-of-pocket cost. 

BASE_ENCOUNTER_COST | The flat base cost of the visit itself, before any procedures are added.Useful for benchmarking facility-level costs. 

REASONDESCRIPTION | The medical reason or diagnosis that triggered this encounter (e.g.,"Acute bronchitis"). Nullable - not all visits have a recorded reason. 

Total Minutes | (Power Query) Duration of the encounter in whole minutes, rounded up. Computed as Number.RoundUp(Duration.TotalMinutes([STOP] - [START])). 

Hour | (DAX) Hour of day extracted from START, as an integer from 0 (midnight) to 23 (11 PM). Basis for the hourly distribution chart. 

Hour Display | (DAX) Hour + 1, giving a 1–24 scale for more intuitive display in visuals. 

# procedures 

# Column | Description 

ENCOUNTER | Foreign key linking to encounters[Id]. Ties each procedure back to the visit it was performed in. 

PATIENT | Foreign key linking to patients[Id]. Duplicated here for convenience - allows direct filtering by patient without going through encounters. 

CODE | SNOMED CT medical code for the procedure. Stored as text - do not aggregate numerically. 

DESCRIPTION | Human-readable name of the procedure (e.g., "Colonoscopy"). Used as the display label in procedure charts and tables. 

COST PER PROCEDURE | Cost of this specific procedure in USD. Summed by the $ Procedure Cost measure. Note: the raw column in the file has a typo ("COST PER PORCEDURE") that must be fixed in Power Query. 

START | Date/time the procedure was performed. Used to link procedures to the Calendar table for time-based analysis.  

# patients 

# Column | Description 

Id | Unique patient identifier. Referenced by encounters[PATIENT] and procedures[PATIENT]. 

BIRTHDATE | Patient date of birth. Used to calculate the Age calculated column. 

DEATHDATE | Date of death. Null for living patients. Used to compute IsDeceased and # Deceased Patients. 

GENDER | Patient gender: M or F. Used in the Demographics page donut chart. 

RACE | Patient racial category (e.g., white, black, asian). Used for race distribution analysis. 

ETHNICITY | Patient ethnic background (e.g., hispanic, nonhispanic). Available for additional demographic filtering. 

MARITAL | Marital status code (e.g., M = Married, S = Single). Available as a slicer dimension. 

CITY | City of the patient's residential address. 

STATE | State of the patient's residential address. Used in the filled map on the Geographic page. 

LAT | Geographic latitude of the patient's address. Used to plot patient locations on the bubble map. 

LON | Geographic longitude of the patient's address. Used alongside LAT on the bubble map. 

# payers 

# Column | Description 

Id | Unique payer identifier. Linked from encounters[PAYER]. 

NAME | Insurance company name (e.g., "Aetna", "Medicare"). Used as the primary label in all payer visuals and slicers. 

STATE_HEADQUARTERED | State where the insurance company is based. Useful for geographic payer analysis. 

CITY | City of the payer's headquarters. 

ZIP | Zip code of the payer's headquarters. Must be changed from Int64 to Text in Power Query - zip codes are identifiers, not numbers. 

PHONE | Contact phone number for the payer. 

# organizations 

# Column | Description 

Id | Unique facility identifier. Linked from encounters[ORGANIZATION]. 

NAME | Healthcare facility name. Used as the primary label in facility charts, slicers, and the geographic map. 

CITY | City where the facility is located. 

STATE | State where the facility is located. 

ZIP | Facility zip code. Must be changed from Int64 to Text in Power Query. 

LAT | Geographic latitude of the facility. Used to plot facility locations on the bubble map. 

LON | Geographic longitude of the facility. Used alongside LAT on the bubble map. 

# Calendar  (DAX) 

# Column | Description 

Date | Full date value. Primary key of the Calendar table. All fact tables connect to this column. 

Year | Calendar year as an integer (e.g., 2020). Used in year slicers and YoY time intelligence measures. 

Month | Month name as text (e.g., "January"). Used as chart axis labels. 

Month Number | Month as an integer (1–12). Used to sort months correctly in visuals. 

Day Name | Day of the week as text (e.g., "Monday"). Available for day-of-week analysis. 

Day Number | Day of the week as an integer (1–7). Used to sort Day Name correctly. 

Season | Season name (Spring, Summer, Fall, Winter). Derived from month number. 

Quarter Number | (to be added) Quarter as an integer (1–4). Required for sorting quarters and for QTD measures. 

Quarter | (to be added) Quarter label as text (Q1–Q4). Used in the Financial Overview slicer and quarterly trend charts. 

# 3. Data Cleaning Checklist 
Apply the following checks to all tables before building any measures or visuals. 

# Check | What to Do | Scope 

Check for Duplicate Rows | Apply Table.Distinct() to ensure no row appears more than once. A duplicate encounter or patient corrupts all count measures. | All tables 

Check for Null Values | Apply Table.ReplaceErrorValues() on all columns. Review nullable columns (DEATHDATE, REASONDESCRIPTION) - these are intentionally nullable and should not be filled. | All tables 

Verify Data Types | Confirm: dates as date/datetime, cost columns as decimal, ID and code columns as text. Change ZIP from Int64 to Text in payers and organizations. | All tables 

Remove Blank Rows | Drop rows where all key values are empty or null. | All tables 

Fix Column Name Typo | Rename "COST PER PORCEDURE" to "COST PER PROCEDURE" in the procedures Rename step. The $ Procedure Cost measure depends on the correct name. | procedures 

Remove Redundant Column | Delete "START - Copy" from encounters - it was created only for the Calendar join and is no longer needed once the relationship is updated. | encounters 

Verify Calendar Range | Confirm the CALENDAR() formula spans full years: from Jan 1 of MIN(encounters[START]) year to Dec 31 of MAX(encounters[STOP]) year. | Calendar 

Mark Calendar as Date Table | Right-click Calendar[Date] in Model View and select Mark as Date Table. Required for TOTALYTD and TOTALMTD to return correct results. | Calendar 
 
# 4. Model Setup 
These steps configure the data model after loading and cleaning the tables. They are done once in the Model View or via DAX, not in Power Query. 

# Step | What to Do 

Verify Relationships | Confirm all fact-to-dimension relationships exist:   encounters[PATIENT] → patients[Id]   encounters[PAYER] → payers[Id] encounters[ORGANIZATION] → organizations[Id] encounters[START] → Calendar[Date]   procedures[START] → Calendar[Date] procedures[ENCOUNTER] → encounters[Id] Add any missing links. All relationships are Many-to-One (fact to dimension). 

Fix SummarizeBy on Code Columns | Set SummarizeBy = None on encounters[CODE], encounters[REASONCODE], procedures[CODE]. These are text identifiers - the default Sum aggregation has no meaning on them and causes confusion in auto-generated visuals. 

Set Sort By Column | Calendar[Month] → sort by Calendar[Month Number] Calendar[Day Name] → sort by Calendar[Day Number] Calendar[Quarter] → sort by Calendar[Quarter Number]  (after adding those columns) This ensures correct chronological order in all charts. 

Create _Measures Table | In DAX, create an empty table: _Measures = ROW("x", BLANK()). Hide the "x" column. This table is used to organize all DAX measures in one place, keeping them separate from the data tables. 

# 5. Calculated Columns 

Columns marked (*) already exist in the current model. The rest are new and will be added during the build. 

# Age  -  patients  (*) 

-Purpose: The patient's age in whole years. For living patients, age is calculated up to today. For deceased patients, age is calculated up to the date of death. 

-Why we need it: BIRTHDATE alone cannot be used for age grouping or numeric filtering. This converts the birthdate into a usable integer that drives the Age Group column. 

*Age=INT(YEARFRAC('patients'[BIRTHDATE],IF(ISBLANK('patients'[DEATHDATE]),TODAY(),'patients'[DEATHDATE]))) 

# Age Group  -  patients  (*) 

-Purpose: Assigns each patient to an age bracket: Children (under 18), Youth (18-35), Adults (36-55), Old (over 55). 

-Why we need it: Enables grouping patients by life stage in demographic visuals instead of showing individual ages. 

*Age Group = SWITCH(TRUE(), 'patients'[Age] < 18, "Children", 'patients'[Age] <= 35, "Youth",'patients'[Age] <= 55, "Adults", "Old") 

*Note: Fix required: the original formula includes a "Dead" bracket - remove it. IsDeceased handles mortality separately. Also trim leading/trailing spaces from all bracket values. 

# IsDeceased  -  patients  (new) 

-Purpose: A boolean flag (TRUE/FALSE) that marks whether a patient has a recorded death date. 

-Why we need it: Mortality is independent of age group. A deceased patient can be any age.Separating them allows independent filtering on both dimensions. 

*IsDeceased = NOT ISBLANK('patients'[DEATHDATE]) 

# Full Name  -  patients  (*) 

-Purpose: Combines FIRST and LAST name into a single display field. 

-Why we need it: Used in tables and tooltips where showing a patient's full name in one column is cleaner than two separate fields. 

*Full Name = Text.Trim([FIRST]) & " " & Text.Trim([LAST])   (Power Query) 

*Note: Already exists. Add Text.Trim on both FIRST and LAST to avoid spaces in displayed names. 

# Hour  -  encounters  (*) 

-Purpose: Extracts the hour of day from the encounter START time as an integer from 0 to 23. 

-Why we need it: Used as the basis for Hour Display and for hourly distribution analysis to identify peak staffing hours. 

*Hour = HOUR('encounters'[START]) 

# Hour Display  -  encounters  (*) 

-Purpose: Converts the 0-23 hour value to a 1-24 display label for visuals. 

-Why we need it: Showing "1" instead of "0" for midnight is more intuitive for end users reading the hourly chart. 

*Hour Display = 'encounters'[Hour] + 1 

# Total Minutes  -  encounters  (*) 

-Purpose: The duration of an encounter in whole minutes, rounded up. 

-Why we need it: The raw Duration column stores values as a fraction of days and is not directly readable. Total Minutes converts it into a meaningful numeric unit used in all duration-related measures. 

*Total Minutes = Number.RoundUp(Duration.TotalMinutes([STOP] - [START])) (Power Query) 

# Quarter Number  -  Calendar  (new) 

-Purpose: The numeric quarter (1 through 4) for each calendar date. 

-Why we need it: Required for QTD measures and for correct visual sorting of quarters. 

*Quarter Number = INT((MONTH('Calendar'[Date]) + 2) / 3) 

# Quarter  -  Calendar  (new) 

-Purpose: A text label in the format Q1, Q2, Q3, Q4 for display in slicers and chart axes. 

-Why we need it: Used as a slicer on the Financial Overview page and as a chart axis for quarterly trend analysis. 

*Quarter = "Q" & 'Calendar'[Quarter Number] 

*Note: After creating this column, set Sort By Column = Quarter Number to ensure correct sort order in visuals. 
 
# 6. DAX Measures 
Measures marked (*) already exist in the current model. All measures reference columns confirmed to exist in the open Power BI file. 

# Volume Measures 

# Encounters  (*) 

-Measures: Total number of patient visits within the selected date range. 

-Why we need it: The primary operational volume KPI - used on almost every page of the report. 

*Encounters = COUNTROWS('encounters') 

# Patients  (*) 
-Measures: Count of distinct patients who had at least one encounter. 

-Why we need it: Differs from COUNTROWS(patients) - counts only active patients based on actual visit records, not all patients in the dimension table. 

*Patients = DISTINCTCOUNT('encounters'[PATIENT]) 

*Note: Based on encounters, not the patients table. A patient with no encounters is not counted here. 

# Procedures  (*) 
-Measures: Total number of medical procedures performed. 

-Why we need it: Complements # Encounters with a clinical volume perspective - one encounter can involve multiple procedures. 

*Procedures = COUNTROWS('procedures') 

# Emergency Encounters  (*) 

-Measures: Count of encounters classified specifically as "emergency". 

-Why we need it: Emergency visits carry the highest cost and resource load. Tracking them separately is critical for capacity and staffing decisions. 

*Emergency Encounters = CALCULATE([# Encounters], 'encounters'[ENCOUNTERCLASS] = "emergency") 

# Inpatient Encounters  (new) 

-Measures: Count of encounters where the patient was admitted as inpatient. 

-Why we need it: Inpatient admissions directly relate to bed capacity and length-of-stay management. 

*Inpatient Encounters = CALCULATE([# Encounters], 'encounters'[ENCOUNTERCLASS] = "inpatient") 

# Outpatient Encounters  (new) 

-Measures: Count of outpatient / ambulatory clinic visits. 

-Why we need it: Balances the encounter mix picture alongside emergency and inpatient volumes.  

*Outpatient Encounters = CALCULATE([# Encounters], 'encounters'[ENCOUNTERCLASS] = "outpatient") 

# % Emergency Rate  (new) 

-Measures: Emergency encounters as a percentage of total encounters. 

-Why we need it: A high rate signals pressure on the emergency department or a gap in preventive and primary care access. 

*% Emergency Rate = DIVIDE([# Emergency Encounters], [# Encounters], BLANK()) 

# % Encounters by Class  (new) 

-Measures: Each encounter type's share of total encounter count in the current filter context. 

-Why we need it: Powers the Donut chart on the Operations page to display the encounter type mix as percentages. 

*% Encounters by Class = DIVIDE([# Encounters], CALCULATE([# Encounters], ALL('encounters'[ENCOUNTERCLASS])), BLANK()) 

# Avg Encounters per Patient  (new) 

-Measures: Average number of visits per distinct patient. 

-Why we need it: Measures care utilization intensity. A higher average may indicate strong follow-up care or a high proportion of chronic condition patients. 

*Avg Encounters per Patient = DIVIDE([# Encounters], [# Patients], BLANK()) 

# Financial Measures

# $ Total Revenue  (*) 

-Measures: Sum of TOTAL_CLAIM_COST across all encounters - the total billed amount. 

-Why we need it: The primary financial KPI. Represents total billing regardless of who pays. 

*$ Total Revenue = SUM('encounters'[TOTAL_CLAIM_COST]) 

# $ Payer Coverage  (*) 

-Measures: Sum of PAYER_COVERAGE - the portion paid by insurance companies. 

-Why we need it: Compared against Total Revenue to measure how effectively insurance absorbs the billing. 

*$ Payer Coverage = SUM('encounters'[PAYER_COVERAGE]) 

# $ Patient Out of Pocket  (*) 

-Measures: The amount patients are responsible for after insurance coverage. 

-Why we need it: Measures the real financial burden on patients. A key indicator of care accessibility and contract quality. 

*$ Patient Out of Pocket = [$ Total Revenue] - [$ Payer Coverage] 
 
# $ Procedure Cost  (*) 

-Measures: Total cost of all medical procedures performed. 

-Why we need it: Complements $ Total Revenue with a clinical cost lens - useful for procedure-level profitability analysis. 

*$ Procedure Cost = SUM('procedures'[COST PER PROCEDURE]) 

*Note: Requires fixing the column name typo in Power Query first: "COST PER PORCEDURE" must be renamed to "COST PER PROCEDURE". 

# % Coverage Rate  (*) 

-Measures: The percentage of total billed revenue that insurance covers. 

-Why we need it: The core metric for evaluating payer contract quality. Compared across payers and over time. 

*% Coverage Rate = DIVIDE([$ Payer Coverage], [$ Total Revenue], BLANK()) 

*Note: Fixed from original: alternate result changed from 0 to BLANK(). Returning 0 falsely implies zero coverage when no data exists. 

# $ Avg Revenue per Encounter  (new) 

-Measures: Average billed amount per visit. 

-Why we need it: Measures the financial yield of each encounter. 

*$ Avg Revenue per Encounter = DIVIDE([$ Total Revenue], [# Encounters], BLANK()) 

# $ Avg Procedure Cost  (new) 

-Measures: Average cost of a single medical procedure. 

-Why we need it: Used to compare procedure pricing across types and facilities, and to track cost changes over time. 

*$ Avg Procedure Cost = DIVIDE([$ Procedure Cost], [# Procedures], BLANK()) 

# % Revenue by Payer  (new) 

-Measures: Each payer's share of total revenue in the current filter context. 

-Why we need it: Reveals revenue concentration risk. A single payer representing over 60% of revenue is a contractual risk. 

*% Revenue by Payer = DIVIDE([$ Total Revenue], CALCULATE([$ Total Revenue], ALL('payers'[NAME])), BLANK()) 

# Time Intelligence Measures 

# $ Total Revenue LY  (*) 

-Measures: Total revenue for the same period in the prior year. 

-Why we need it: The baseline for all YoY calculations. 

*$ Total Revenue LY = CALCULATE([$ Total Revenue], DATEADD('Calendar'[Date], 1, YEAR)) 

*Note: Fix: add formatString "#,0.00" for consistent display with $ Total Revenue. 
 
# Delta $ Total Revenue YoY  (*) 

-Measures: The absolute dollar change in revenue compared to the same period last year. 

-Why we need it: Complements the percentage change - a 10% growth on $1M is far more significant than 10% on $100K. 

*Delta $ Total Revenue YoY = VAR PY = CALCULATE([$ Total Revenue], DATEADD('Calendar'[Date], -1, YEAR)) RETURN [$ Total Revenue] - PY 

*Note: Fixed from original: removed non-standard backtick notation. 

# % Total Revenue YoY  (*) 

-Measures: Year-over-year revenue growth rate as a percentage. 

-Why we need it: Shows whether revenues are growing or declining vs. last year. 

*% Total Revenue YoY = DIVIDE([$ Total Revenue] - [$ Total Revenue LY], [$ Total Revenue LY], BLANK()) 

# $ Total Revenue YTD  (new) 

-Measures: Cumulative revenue from the start of the year to the current date. 

-Why we need it: Tracks progress toward annual goals. 

*$ Total Revenue YTD = TOTALYTD([$ Total Revenue], 'Calendar'[Date]) 

*Note: Requires Calendar to be marked as a Date Table. 

# $ Total Revenue MTD  (new) 

-Measures: Cumulative revenue from the start of the current month. 

-Why we need it: Tracks in-month performance before the month closes. 

*$ Total Revenue MTD = TOTALMTD([$ Total Revenue], 'Calendar'[Date]) 

# $ Revenue 3M Rolling Avg  (new) 

-Measures: Average monthly revenue over the trailing three months. 

-Why we need it: Smooths out seasonal spikes and reveals the underlying revenue trend more clearly than the raw monthly line. 

*$ Revenue 3M Rolling Avg = AVERAGEX(DATESINPERIOD('Calendar'[Date], LASTDATE('Calendar'[Date]), -3, MONTH), [$ Total Revenue]) 

# Patient & Operational Measures 

# Deceased Patients  (new) 

-Measures: Count of patients who have a recorded DEATHDATE. 

-Why we need it: A clinical outcome indicator used alongside % Mortality Rate. 

*#Deceased Patients = CALCULATE(DISTINCTCOUNT('patients'[Id]), NOT ISBLANK('patients'[DEATHDATE])) 

# % Mortality Rate  (new) 

-Measures: Deceased patients as a percentage of all patients in the patients table. 

-Why we need it: A population-level health quality indicator. A rising rate warrants clinical investigation. 

*% Mortality Rate = DIVIDE([# Deceased Patients], COUNTROWS('patients'), BLANK()) 

# Avg Duration (Minutes)  (new) 

-Measures: Average encounter duration in minutes. 

-Why we need it: Measures operational efficiency per encounter class. 

*Avg Duration (Minutes) = DIVIDE(SUM('encounters'[Total Minutes]), [# Encounters], BLANK()) 

# Encounters Rank by Org  (new) 

-Measures: Ranks each healthcare facility by encounter count, with 1 being the highest volume. 

-Why we need it: Used to identify the busiest facilities for resource allocation and performance benchmarking. 

*#Encounters Rank by Org = RANKX(ALL('organizations'[NAME]), [# Encounters],, DESC, DENSE) 

# 7. Report Pages 
Every visual below uses only columns and measures confirmed to exist in the current model or created in the steps above. 

# Page 1 - Home  (new) 

-Purpose: Main entry point. Gives executives a quick KPI snapshot and navigation buttons to all other pages. 

-Visuals: 
* 5 KPI cards: # Encounters, # Patients, $ Total Revenue, % Coverage Rate, % Emergency Rate - each with the YoY change shown below the value
* Line chart: monthly $ Total Revenue trend - X-axis: Calendar[Month Number] grouped by Calendar[Year]
* 5 navigation buttons linking to each of the other report pages - Text card showing the last data refresh date 

-Slicers:
* Calendar[Year] - tile style
* organizations[NAME] - dropdown 

-Data source: encounters (all financial and volume measures), Calendar[Year], organizations[NAME] 

# Page 2 - Financial Overview 

-Purpose: Revenue, payer coverage, and patient out-of-pocket analysis for finance and revenue cycle teams. 

-Visuals: 
* 4 KPI cards: $ Total Revenue, $ Payer Coverage, $ Patient Out of Pocket, % Coverage Rate - with YoY delta below each
* Line chart: $ Total Revenue vs $ Total Revenue LY by month - current year as solid line, prior year as dashed
* Clustered bar chart: $ Total Revenue and $ Payer Coverage side by side per payer, sorted descending by revenue
* Area chart: $ Total Revenue YTD by month
* 2 cards: Delta $ Total Revenue YoY and % Total Revenue YoY 

-Slicers:
* Calendar[Year]
* Calendar[Quarter] (after adding the Quarter column)
* payers[NAME]
* organizations[NAME] 

-Data source: encounters[TOTAL_CLAIM_COST, PAYER_COVERAGE], payers[NAME], Calendar[Date, Year, Month Number, Quarter] 

# Page 3 - Patient Demographics  (new) 

-Purpose: Patient population profile by age, gender, race, and geographic location.  

-Visuals: 
* 4 KPI cards: # Patients, # Deceased Patients, % Mortality Rate, Avg Encounters per Patient
* Bar chart: # Encounters by patients[Age Group]
* Donut chart: # Patients by patients[GENDER]
* Bar chart: # Patients by patients[RACE]
* Bubble map: patients[LAT] and patients[LON] - bubble size = # Patients per city
* Table: Age Group | # Patients | # Encounters | Avg Encounters per Patient 

-Slicers:
* patients[GENDER]
* patients[RACE]
* patients[STATE]
* patients[Age Group] 

-Data source: patients[Id, BIRTHDATE, DEATHDATE, GENDER, RACE, STATE, LAT, LON, Age Group] 

# Page 4 - Operations & Efficiency  (new) 

-Purpose: Encounter volume, class mix, duration, hourly patterns, and top procedures for operations teams. 

-Visuals: 
* 5 KPI cards: # Encounters, # Emergency Encounters, % Emergency Rate, Avg Duration (Minutes), # Procedures
* Donut chart: # Encounters by encounters[ENCOUNTERCLASS]
* Horizontal bar chart: Avg Duration (Minutes) by ENCOUNTERCLASS
* Line chart: # Encounters by month - volume trend over time
* Line chart: # Encounters by encounters[Hour Display] - shows which hours of the day are busiest
* Table: Top 15 procedures - procedures[DESCRIPTION] | # Procedures | $ Avg Procedure Cost
* Horizontal bar chart: Top 15 encounters[REASONDESCRIPTION] by # Encounters 

-Slicers:
* Calendar[Year]
* encounters[ENCOUNTERCLASS]
* organizations[NAME] 

-Data source: encounters[ENCOUNTERCLASS, Total Minutes, Hour Display, REASONDESCRIPTION], procedures[DESCRIPTION, COST PER PROCEDURE] 

# Page 5 - Payer Analysis  (new) 

-Purpose: Payer performance, coverage effectiveness, and patient financial burden broken down by insurer. 

-Visuals:  
* 4 KPI cards: $ Total Revenue, $ Payer Coverage, $ Patient Out of Pocket, % Coverage Rate
* Clustered bar chart: $ Total Revenue and $ Payer Coverage per payer, sorted by revenue
* Scatter chart: X-axis = # Encounters per payer, Y-axis = % Coverage Rate - one dot per payer
* Scorecard table: payers[NAME] | # Encounters | $ Total Revenue | $ Payer Coverage | $ Patient Out of Pocket | % Coverage Rate - with conditional formatting on coverage rate
* Line chart: % Coverage Rate by year for the top payers 

-Slicers: 
* Calendar[Year]
* payers[STATE_HEADQUARTERED]
* organizations[NAME] 

-Data source: payers[NAME, STATE_HEADQUARTERED], encounters[TOTAL_CLAIM_COST, PAYER_COVERAGE] via encounters[PAYER] to payers[Id] 

# Page 6 - Geographic & Facilities  (new) 

-Purpose: Revenue and volume distribution by facility and patient geography to support expansion and resource decisions. 

-Visuals: 
* Filled map: patients[STATE] shaded by $ Total Revenue - state-level revenue concentration
* Horizontal bar chart: # Encounters by organizations[NAME], sorted descending
* Bubble map: organizations[LAT] and organizations[LON] - bubble size = # Encounters
* Table: organizations[NAME] | CITY | STATE | # Encounters | $ Total Revenue | $ Avg Revenue per Encounter 

-Slicers:
* patients[STATE]
* organizations[NAME]
* Calendar[Year] 

-Data source: organizations[NAME, CITY, STATE, LAT, LON], patients[STATE, LAT, LON], encounters via existing relationships. 
