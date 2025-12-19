
# Power BI DAX – Calculated Columns & Measures Explanation

This README explains all the calculated columns and measures used in the **US Road Accident Analysis Dashboard**.
Each formula is explained line-by-line in simple, viva-friendly language.

---

## 1. Accident_Duration_Minutes (Calculated Column)

```DAX
Accident_Duration_Minutes =
DATEDIFF(
    US_Accidents_March23[Start_Time],
    US_Accidents_March23[End_Time],
    MINUTE
)
```

**What it does:**  
Calculates the duration of each accident in minutes.

**Explanation:**  
- `DATEDIFF` finds the difference between start and end time  
- `MINUTE` returns the result in minutes  

---

## 2. Accident_Hour (Calculated Column)

```DAX
Accident_Hour =
HOUR ( US_Accidents_March23[Start_Time] )
```

**What it does:**  
Extracts the hour (0–23) when the accident occurred.

---

## 3. Accident_Year (Calculated Column)

```DAX
Accident_Year =
YEAR(US_Accidents_March23[Start_Time])
```

**What it does:**  
Extracts the year from the accident start time for trend analysis.

---

## 4. Avg_Accident_Duration (Measure)

```DAX
Avg_Accident_Duration =
AVERAGE(US_Accidents_March23[Accident_Duration_Minutes]) / 60
```

**What it does:**  
Calculates average accident duration in hours.

**Explanation:**  
- Average duration is computed in minutes  
- Divided by 60 to convert into hours  

---

## 5. Day_Night (Calculated Column)

```DAX
Day_Night =
IF(
    ISBLANK(US_Accidents_March23[Sunrise_Sunset]),
    "Unknown",
    US_Accidents_March23[Sunrise_Sunset]
)
```

**What it does:**  
Classifies accidents as Day, Night, or Unknown.

---

## 6. Day_of_Week (Calculated Column)

```DAX
Day_of_Week =
FORMAT ( US_Accidents_March23[Start_Time], "dddd" )
```

**What it does:**  
Extracts the day name (Monday–Sunday) from the date.

---

## 7. High_Severity_Percentage (Measure)

```DAX
High_Severity_Percentage =
DIVIDE(
    CALCULATE(
        COUNT(US_Accidents_March23[ID]),
        US_Accidents_March23[Severity] >= 3
    ),
    COUNT(US_Accidents_March23[ID])
)
```

**What it does:**  
Calculates the percentage of high-severity accidents.

**Explanation:**  
- Counts accidents with Severity ≥ 3  
- Divides by total accident count  
- Uses `DIVIDE` to avoid divide-by-zero errors  

---

## 8. Severity_Group (Calculated Column)

```DAX
Severity_Group =
IF(
    US_Accidents_March23[Severity] >= 3,
    "High Severity",
    "Low Severity"
)
```

**What it does:**  
Groups accidents into High Severity and Low Severity.

---

## 9. Temperature_Range (Calculated Column)

```DAX
Temperature_Range =
IF(
    ISBLANK(US_Accidents_March23[Temperature(F)]),
    "Unknown",
    IF(
        US_Accidents_March23[Temperature(F)] < 32, "Cold (<32°F)",
        IF(
            US_Accidents_March23[Temperature(F)] <= 77, "Moderate (32–77°F)",
            "Hot (>77°F)"
        )
    )
)
```

**What it does:**  
Categorizes temperature into Cold, Moderate, Hot, or Unknown.

---

## 10. Total_Accidents (Measure)

```DAX
Total_Accidents =
COUNT(US_Accidents_March23[ID])
```

**What it does:**  
Counts total number of accidents.

---

## 11. Visibility_Range (Calculated Column)

```DAX
Visibility_Range =
IF(
    ISBLANK(US_Accidents_March23[Visibility(mi)]),
    "Unknown",
    IF(
        US_Accidents_March23[Visibility(mi)] <= 1, "Low Visibility",
        IF(
            US_Accidents_March23[Visibility(mi)] <= 5, "Medium Visibility",
            "High Visibility"
        )
    )
)
```

**What it does:**  
Groups visibility into Low, Medium, and High.

---

## 12. Weather_Category (Calculated Column)

```DAX
VAR W = US_Accidents_March23[Weather_Condition]
RETURN
IF(
    ISBLANK(W),
    "Unknown",
    IF(
        CONTAINSSTRING(W, "Rain") || CONTAINSSTRING(W, "Drizzle"), "Rain",
        IF(
            CONTAINSSTRING(W, "Snow") || CONTAINSSTRING(W, "Sleet") || CONTAINSSTRING(W, "Ice"), "Snow",
            IF(
                CONTAINSSTRING(W, "Fog") || CONTAINSSTRING(W, "Mist") || CONTAINSSTRING(W, "Haze"), "Fog / Mist",
                IF(
                    CONTAINSSTRING(W, "Thunder") || CONTAINSSTRING(W, "T-Storm"), "Thunderstorm",
                    IF(
                        CONTAINSSTRING(W, "Wind") || CONTAINSSTRING(W, "Dust") || CONTAINSSTRING(W, "Sand"), "Wind / Dust",
                        IF(
                            CONTAINSSTRING(W, "Clear") || CONTAINSSTRING(W, "Cloudy") || CONTAINSSTRING(W, "Overcast"),
                            "Clear / Cloudy",
                            "Other"
                        )
                    )
                )
            )
        )
    )
)
```

**What it does:**  
Cleans and groups raw weather descriptions into meaningful categories.

---

## Final Note
Calculated columns enrich row-level data, while measures provide dynamic aggregations based on filters and slicers.
Together, they enable interactive and insightful Power BI dashboards.
