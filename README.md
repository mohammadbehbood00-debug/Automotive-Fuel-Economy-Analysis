# Automotive Fuel Economy Analysis

### Exploratory Data Analysis of Vehicle Fuel Economy and Energy Consumption

## 1. Project Overview

This project presents an exploratory data analysis (EDA) of automotive fuel economy and energy consumption using vehicle data published by the U.S. Department of Energy through FuelEconomy.gov.

The dataset contains **50,744 vehicle records**, covering model years **1984–2027**, with 84 original attributes.

The analysis investigates fuel consumption, electricity consumption, historical efficiency trends, vehicle classifications, and relationships between engine characteristics and fuel economy.

The project focuses on data exploration, statistical analysis, visualization, and transparent interpretation rather than predictive modeling.

## 2. Research Objectives

The analysis addresses five main research questions:

1. How are fuel and electricity consumption distributed across vehicle records?
2. How have vehicle energy consumption patterns changed over time?
3. How does energy consumption vary between different vehicle classes?
4. Can changes in vehicle-class composition help explain historical changes in electric vehicle consumption?
5. What relationship exists between engine displacement and fuel consumption?

## 3. Dataset

**Source:** U.S. Department of Energy / FuelEconomy.gov

**Official dataset page:**  
https://www.fueleconomy.gov/feg/download.shtml

**Dataset file:** `vehicles.csv`

| Attribute | Description |
|---|---|
| Records | 50,744 |
| Original columns | 84 |
| Model years | 1984–2027 |
| Vehicle manufacturers | 146 |
| Unique model names | 5,769 |
| Fuel-type categories | 16 |

The dataset includes vehicles powered by gasoline, diesel, electricity, natural gas, hydrogen, and several hybrid or alternative-fuel configurations.

Each record represents a vehicle configuration in the database, not an individual vehicle sale.

## 4. Technologies and Libraries

The project uses:

- Python
- Pandas
- NumPy
- Matplotlib
- Jupyter Notebook
- ### Dataset Setup

The original dataset is not included in this repository.

1. Visit the official FuelEconomy.gov dataset download page.
2. Download the "Zipped CSV File" for all model years.
3. Extract the archive.
4. Place `vehicles.csv` in the `data/raw/` directory.

**Note:** The official dataset is updated periodically.
This analysis was performed using a snapshot containing
50,744 vehicle records. Results may differ when using
newer dataset versions.

## 5. Data Preparation

The original dataset was preserved throughout the analysis.

The preparation process included:

- Inspecting data types and missing values.
- Verifying record identifiers and duplicate records.
- Investigating technology-specific missing values.
- Examining special cases involving electric and hydrogen vehicles.
- Distinguishing primary and secondary fuel types.
- Creating analysis-specific consumption metrics.
- Validating unit conversions and dataset integrity.

Three primary consumption measures were prepared:

| Metric | Unit |
|---|---|
| Liquid fuel consumption | L/100 km |
| Electricity consumption | kWh/100 km |
| Alternative-fuel energy equivalent | kWh-equivalent/100 km |

These measures are not treated as directly interchangeable.

Alternative-fuel energy equivalents were estimated using gasoline-equivalent energy assumptions.

The final analysis DataFrame contains **92 columns**, and all **50,744 original records** were preserved.

## 6. Exploratory Data Analysis

### 6.1 Fuel Consumption Distribution

The mean combined consumption among records using regular gasoline as their primary fuel was:

**12.10 L/100 km**

The median was:

**11.76 L/100 km**

The distribution exhibited some right-skewness, with relatively fewer high-consumption records.

![Gasoline Consumption Distribution](figures/gasoline_consumption_distribution.png)

### 6.2 Electric Vehicle Consumption Distribution

The analysis included **1,693 battery-electric vehicle records**.

Their mean electricity consumption was:

**23.22 kWh/100 km**

The median was:

**22.56 kWh/100 km**

The distribution showed a right tail containing several relatively high-consumption vehicle configurations.

![EV Consumption Distribution](figures/ev_energy_consumption_distribution.png)

### 6.3 Historical Fuel Consumption Trends

Regular-gasoline vehicle records showed a long-term reduction in average fuel consumption.

For example, average consumption changed from:

- **10.16 L/100 km** in model year 2017
- **9.69 L/100 km** in model year 2026

These results describe the vehicle configurations represented in the dataset rather than sales-weighted national fuel consumption.

![Gasoline Historical Trend](figures/gasoline_historical_trend.png)

### 6.4 Historical Electric Vehicle Trends

Electric vehicle consumption followed a different pattern.

The mean electricity consumption of EV records increased from:

**19.77 kWh/100 km in 2018**

to:

**24.25 kWh/100 km in 2024**

It subsequently decreased to:

**23.13 kWh/100 km in 2026**

These changes do not necessarily indicate technological regression.

Changes in the composition of available vehicle models and classes may contribute to the observed trends.

![EV Historical Trend](figures/ev_historical_trend.png)

### 6.5 Vehicle Class Analysis

Two periods were compared:

**2017–2019** and **2024–2026**.

The mean EV electricity consumption increased from:

**20.08 to 23.78 kWh/100 km**

Vehicle-class distributions also changed substantially.

A class-standardized analysis was conducted using six classes with sufficient records in both periods.

After applying the older period's class weights, the estimated within-class consumption increase was:

**2.67 kWh/100 km**

However, these selected classes represented only **55.66% of the newer period's records**.

Therefore, the result should not be generalized to all EV records without additional analysis.

![EV Class Comparison](figures/ev_within_class_comparison.png)

### 6.6 Engine Displacement and Fuel Consumption

A correlation analysis was performed using **45,191 gasoline-powered, non-hybrid vehicle records** with valid engine-displacement information.

The results were:

| Statistic | Value |
|---|---:|
| Pearson correlation | 0.8062 |
| Spearman correlation | 0.8320 |

Both coefficients indicate a strong positive association between engine displacement and fuel consumption within the selected records.

However, these correlations do not establish a causal relationship.

Vehicle class, model year, weight, engine technology, and other characteristics may also influence consumption.

![Engine Displacement vs Fuel Consumption](figures/engine_displacement_vs_consumption.png)

## 7. Key Findings

The exploratory analysis identified several important patterns:

1. Average fuel consumption among regular-gasoline vehicle records declined substantially over the historical period.
2. EV electricity consumption varied considerably across vehicle configurations and model years.
3. Changes in EV class composition were associated with changes in average electricity consumption.
4. Higher electricity consumption was also observed within several shared vehicle classes in the newer comparison period.
5. Engine displacement showed a strong positive association with fuel consumption among selected non-hybrid gasoline vehicles.

These findings are descriptive and should not be interpreted as causal conclusions.

## 8. Limitations

Several limitations must be considered:

- Vehicle records are not weighted by production or sales volumes.
- Recent model-year data may be incomplete.
- Vehicle categories and their representation vary across years.
- Some energy-related attributes have technology-specific meanings.
- Plug-in hybrids operate under different fuel and electricity usage conditions.
- Alternative-fuel metrics require careful interpretation.
- Some class-level comparisons rely on relatively small historical samples.
- The analysis does not fully control for vehicle weight, power, aerodynamic characteristics, or all drivetrain differences.

## 9. Project Structure

```text
Automotive Fuel Economy Analysis/
│
├── Automotive_Fuel_Economy_Analysis.ipynb
├── README.md
│
├── data/
│   └── raw/
│       └── vehicles.csv
│
└── figures/
    ├── gasoline_consumption_distribution.png
    ├── ev_energy_consumption_distribution.png
    ├── gasoline_historical_trend.png
    ├── ev_historical_trend.png
    ├── ev_within_class_comparison.png
    └── engine_displacement_vs_consumption.png
```

## 10. Running the Project

Install the required Python packages:

```bash
python -m pip install pandas numpy matplotlib ipykernel
```

Open the notebook:

`Automotive_Fuel_Economy_Analysis.ipynb`

Ensure that the original dataset is located at:

`data/raw/vehicles.csv`

Select a Python kernel and execute the notebook cells in order.

The visualizations will be saved in the `figures` directory.

## 11. Data Attribution

The vehicle dataset is provided by the U.S. Department of Energy through FuelEconomy.gov.

Official source:  
https://www.fueleconomy.gov/feg/download.shtml

The original data source is acknowledged separately from the analysis and visualizations produced in this project.

## 12. AI Assistance Disclosure

AI tools were used to assist with code development, debugging, documentation structure, and analytical discussions.

Computed results were checked against notebook outputs, and methodological limitations are documented.

The project does not claim that AI-assisted analysis establishes causal relationships or validates every underlying vehicle record.

## 13. Project Status

**Exploratory analysis completed.**

The project includes data preparation, descriptive statistics, historical analysis, vehicle-class comparisons, correlation analysis, and six saved visualizations.

The notebook has passed its structural checks and a clean-kernel execution test.

---

**Project:** Automotive Fuel Economy Analysis  
**Language:** Python  
**Analysis Type:** Exploratory Data Analysis (EDA)