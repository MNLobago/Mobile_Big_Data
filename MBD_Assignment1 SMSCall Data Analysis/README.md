
# 📱 Mobile Phone Activity Analysis (Milan, Nov 2013)

## Assignment 1 – Mobile & Big Data Analytics

**Dataset:** Telecom Italia – SMS, Call, Internet Activity (Milan)  
**Period analyzed:** November 2, 4, and 6, 2013  
**Author:** *Moan Lobago*

***

## 1. Overview of the Approach

This project analyzes mobile phone activity data from the Telecom Italia Big Data Challenge dataset, focusing on **SMS, call, and internet usage** across the city of Milan.  
The city is spatially divided into **10,000 grid squares (CellIDs)**, and activity is recorded **hourly** for each grid and country code.

The main objectives were to:

*   Load and merge multiple daily datasets into a single analysis‑ready dataframe
*   Clean and preprocess the data (date/time features, missing values)
*   Aggregate activity across **time**, **grids**, and **countries**
*   Identify temporal patterns in communication behavior
*   Compare **domestic vs international** activity
*   Quantify relationships between different activity types

All analysis was performed using **Python**, primarily with `pandas`, `numpy`, `matplotlib`, and `seaborn`.

***

## 2. Data Loading and Preparation

### 2.1 Data Sources

The following files were used:

*   `sms-call-internet-mi-2013-11-02.csv`
*   `sms-call-internet-mi-2013-11-04.csv`
*   `sms-call-internet-mi-2013-11-06.csv`

Each file contains hourly activity aggregated by:

*   Grid square (`CellID`)
*   Country code (`countrycode`)
*   Activity type (SMS in/out, calls in/out, internet traffic)

### 2.2 Data Merging

All three datasets were:

1.  Loaded individually using `pandas.read_csv`
2.  Concatenated into a single dataframe
3.  Converted to proper datetime format

 **Total records after merging:** **6,564,031**

***

## 3. Feature Engineering

The following features were extracted from the `datetime` column:

*   `date`, `year`, `month`, `day`
*   `hour`
*   `day_of_week`, `day_name`
*   `is_weekend`
*   `time_of_day` (Morning, Afternoon, Evening, Night)

### Aggregate Activity Columns

To simplify analysis, the following aggregate columns were created:

```text
total_sms      = smsin + smsout
total_calls    = callin + callout
total_internet = internet
```

***

## 4. Handling Missing Values

Several activity columns contained missing values due to the sparsity of certain country–grid interactions.

### Strategy Used

*   Only **numeric activity columns** were considered:
    *   `smsin`, `smsout`, `callin`, `callout`, `internet`
*   Missing values were filled using the **global mean of each column**

This approach preserves dataset size while maintaining reasonable central tendency for large‑scale temporal analysis.

 After imputation, **no missing values remained**.

***

## 5. Key Findings

### 5.1 Grid and Country Coverage

*   **Unique grid squares (CellID):** 10,000
*   **Unique country codes:** 302

This confirms full spatial coverage of Milan’s grid system and a wide range of international interactions.

***

### 5.2 Temporal Activity Patterns (Across All Grids)

When aggregating activity **across all grid squares**, strong daily patterns emerge:

*   **Peak overall activity hour:** **17:00**
*   **Lowest activity hour:** **04:00**

Calls and internet traffic peak in the late afternoon, while SMS activity peaks slightly earlier around midday.

***

### 5.3 Call Statistics by Hour

Hourly total call volumes were computed by summing calls across **all grids** for each hour (0–23).  
Summary statistics show:

*   Higher mean and variance during business hours
*   Minimal activity during early morning hours (02:00–05:00)

This aligns with typical urban communication behavior.

***

### 5.4 Daytime vs Nighttime Activity

Activity was grouped into:

*   **Daytime:** 06:00–19:59
*   **Nighttime:** 20:00–05:59

Results show that **the majority of total mobile activity occurs during daytime**, reflecting work‑day and social patterns.

***

### 5.5 Domestic vs International Activity

Italy was identified using country code **39**.
![International vs domestic](./IMGs/International%20vs%20domestic.png)
Two categories were compared:

*   **Domestic:** Italian traffic
*   **International:** Non‑Italian traffic

Hourly patterns reveal:

*   International calls follow similar temporal trends to domestic calls
*   International calls are **more incoming than outgoing**
*   International SMS and calls form a substantial portion of total activity

Country code `0` (unspecified/unknown) was handled carefully and discussed explicitly in the analysis to avoid misclassification bias.

***

### 5.6 Relationship Between SMS and Calls (Grid Level)

To assess whether communication types are related:

*   Activity was aggregated **per grid square**
*   Correlation was computed between total SMS and total calls

![SMS volume and Call volume Corr](./IMGs/SMS%20volume%20and%20Call%20volume%20Corr.png)

 **Strong positive correlation (≈ 0.9862)**

This indicates that grids with high SMS usage also tend to have high call volumes.

***

## 6. Statistical Comparisons

Numerical comparisons were performed using **NumPy**, including:

*   Correlation analysis
*   Hourly distribution comparisons
*   Incoming vs outgoing call ratios

These quantitative methods support observed behavioral trends in the data.

***

## 7. How to Run the Analysis

1.  Clone the repository
2.  Install required libraries:
    ```bash
    pip install pandas numpy matplotlib seaborn
    ```
3.  Open and run `MBD_Interactive_session_1.ipynb` sequentially

***

## 8. Summary

This analysis demonstrates how large‑scale mobile phone data can be used to:

*   Identify urban communication rhythms
*   Compare domestic and international usage
*   Reveal strong relationships between different activity types
*   Understand how activity varies across time and space in a city

The results are consistent with known urban behavior patterns and highlight the value of spatio‑temporal aggregation in mobile data analytics.

