# Traffic Crashes Business Intelligence Dashboard

## DSA 3050A – Business Intelligence & Data Visualization

## 1. Project Overview

This project uses Microsoft Power BI to analyse traffic crash data and transform raw records into an interactive Business Intelligence dashboard.


The analysis focuses on crash frequency, injuries, fatalities, crash types, time, weather, lighting, hit-and-run activity and location patterns.

---

## 2. Dataset

### Dataset

**Traffic Crashes 2024–2025**

### Source

[https://data.cityofchicago.org/Transportation/Traffic-Crashes-Crashes/85ca-t3if/about_data]

### Why This Dataset?

The dataset was selected because it contains a large number of real-world traffic crash records with numerical, categorical, date/time and location variables.

### Main Variables

- `CRASH_RECORD_ID`
- `CRASH_DATE`
- `CRASH_TYPE`
- `INJURIES_TOTAL`
- `INJURIES_FATAL`
- `NUM_UNITS`
- `WEATHER_CONDITION`
- `LIGHTING_CONDITION`
- `ROADWAY_SURFACE_COND`
- `BEAT_OF_OCCURRENCE`
- `HIT_AND_RUN_I`
- `LATITUDE`
- `LONGITUDE`

### Business Problem

The project investigates traffic crash patterns and identifies important trends in crash frequency, severity, time, conditions and location.

### Business Questions

1. What is the total number of crashes?
2. How many injuries occurred?
3. How many crashes resulted in fatalities?
4. Which crash types are most common?
5. Which year has the most crashes?
6. Which time of day has the highest crash frequency?
7. Which weather conditions have the most crashes?
8. Which lighting conditions have the highest crash count?
9. What proportion of crashes are hit-and-run?
10. Are crash patterns changing between 2024 and 2025?

---

## 3. Power Query

Power Query was used to clean and prepare the raw dataset.

### Transformation 1 – Data Types
Date, numerical and geographic fields were assigned appropriate data types.

### Transformation 2 – Remove Unnecessary Columns
Irrelevant fields were removed to simplify the analysis.

### Transformation 3 – Missing Values
Missing values were reviewed and handled appropriately.

### Transformation 4 – Duplicate Check
`CRASH_RECORD_ID` was checked to ensure crash records were not duplicated.

### Transformation 5 – Extract Year
Year was extracted from the crash date for yearly comparison.

### Transformation 6 – Extract Month
Month was extracted to support monthly trend analysis.

### Transformation 7 – Time of Day
Crash hours were grouped into Morning, Afternoon, Evening and Night.

### Transformation 8 – Analytical Categories
Relevant crash, weather, lighting, hit-and-run and location fields were prepared for analysis.

The cleaned table was loaded into Power BI as:

**`Data`**

---

## 4. Data Model

### Fact Table

**`Data`**

The `Data` table contains the individual traffic crash records and provides the main data used for analysis.

### Date Table

**`DimDate`**

Contains:

- Date
- Year
- Month
- Quarter
- Day
- Day Name

### Relationship

```text
DimDate[Date] 1 ─────── * Data[CrashDate]
```

## Dimension Table – `DimLocation`

`DimLocation` provides location-related information for analysing where crashes occur.

It supports analysis of geographic patterns and high-risk locations.

The dimension includes location information such as:

- Police beat
- Street/location information
- Geographic coordinates

This dimension allows the dashboard to examine crash frequency and severity by location.

---

##  Dimension Table – `DimCrashType`

`DimCrashType` contains descriptive crash classification information.

It supports analysis by:

- Crash type
- First crash type
- Damage classification

This dimension allows users to compare the frequency and characteristics of different crash types.

---

## Dimension Table – `DimConditions`

`DimConditions` contains descriptive information about the environmental and roadway conditions associated with crashes.

It supports analysis of:

- Weather
- Lighting
- Road surface condition
- Road defects
- Traffic control

This dimension is used to investigate the conditions under which crashes occur.

---

## 5. DAX

The dashboard uses meaningful DAX measures for crash, injury, fatality and hit-and-run analysis.

### Total Crashes

```DAX
Total Crashes =
DISTINCTCOUNT(Data[CRASH_RECORD_ID])


Counts unique crash records.

### Total Injuries

```DAX
Total Injuries =
SUM(Data[INJURIES_TOTAL])
```

Calculates total injuries.

### Total Fatalities

```DAX
Total Fatalities =
SUM(Data[INJURIES_FATAL])
```

Calculates total fatalities.

### Injury Crashes

```DAX
Injury Crashes =
CALCULATE(
    [Total Crashes],
    Data[INJURIES_TOTAL] > 0
)
```

Counts crashes involving injuries.

### Fatal Crashes

```DAX
Fatal Crashes =
CALCULATE(
    [Total Crashes],
    Data[INJURIES_FATAL] > 0
)
```

Counts crashes involving fatalities.

### Hit and Run Crashes

```DAX
Hit and Run Crashes =
CALCULATE(
    [Total Crashes],
    Data[HIT_AND_RUN_I] = "Y"
)
```

Counts hit-and-run crashes.

### Hit and Run Rate %

```DAX
Hit and Run Rate % =
DIVIDE(
    [Hit and Run Crashes],
    [Total Crashes],
    0
)
```

Calculates the proportion of crashes that are hit-and-run.

### Average Injuries per Crash

```DAX
Average Injuries per Crash =
DIVIDE(
    [Total Injuries],
    [Total Crashes],
    0
)
```

Calculates the average number of injuries per crash.

---

## 6. Dashboard

The Power BI dashboard is divided into 6 pages to provide an overview, detailed analysis and advanced diagnostic insights.

### Executive Overview

Shows:

* Total Crashes
* Total Injuries
* Total Fatalities
* Hit-and-Run Rate
* Crash trends
* Crash types


**Purpose:** What happened?

### Detailed Analysis

Shows:

* Crash types
* Time of day
* Weather conditions
* Lighting conditions
* Yearly patterns
* Injury patterns

**Purpose:** When and under what conditions are crashes occurring?

### Advanced / Diagnostic Analysis

Shows:

* Police beat analysis
* High-risk locations
* Injuries
* Fatalities
* Hit-and-run activity
* Crash severity

**Purpose:** What requires attention?

---

## 7. Business Question Answers

### Total Crashes

**More than 221,000**

### Total Injuries

**More than 51,000**

### Fatal Crashes

**196**

### Most Common Crash Type

**Non-Injury / Drive Away**

### Year with Most Crashes

**2024**

### Highest Crash Frequency by Time

**Afternoon**

### Weather with Most Crashes

**Clear**

### Lighting Condition with Most Crashes

**Daylight**

### Hit-and-Run Proportion

**0.30%**

### Change Between 2024 and 2025

**Yes.** 2024 had the most crashes, injuries and fatalities overall. However, **October 16, 2025** recorded the highest daily crash count.

---

## 8. Key Insights

* More than **221,000 crashes** were recorded.
* More than **51,000 injuries** were recorded.
* **196 crashes** resulted in fatalities.
* **Non-Injury / Drive Away** was the most common crash type.
* **2024** had the highest overall crash burden.
* **Afternoon** had the highest crash frequency.
* **Clear weather** had the highest crash count.
* **Daylight** had the highest crash count among lighting conditions.
* Hit-and-run crashes accounted for approximately **0.30%** of crashes.
* Although 2024 had more crashes overall, **October 16, 2025** had the highest daily crash count.

---

## 9. Recommendations

1. Prioritize police beats with high crash frequency and severe outcomes.
2. Increase traffic monitoring during high-crash periods, particularly afternoons.
3. Consider injury and fatality severity alongside total crash counts.
4. Continue monitoring year-to-year crash trends.
5. Investigate unusually high-crash dates such as October 16, 2025.
6. Use crash frequency, severity, location, time and conditions together when allocating traffic-safety resources.

---


