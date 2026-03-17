# Statement of Work  

## Introduction  

We are tasked with performing exploratory data analysis (EDA) on UK crime data to support location-based decision making.  

The stakeholder’s core questions are:  

- Which locations are most desirable?  
- Which locations are least desirable?  
- What additional insights support sales decisions?  
- What is the general crime landscape across regions?  
- Which two police forces should we investigate further?  

To answer these, we will construct a **ranking framework** based on a spatial risk metric:  

$$
Risk(x) = \sum_i \frac{CrimeWeight_i}{distance(x, crime_i)^\alpha}
$$  

This allows us to quantify how “risky” a location is based on nearby crime severity and proximity.  

The project will be iterative: we begin small, build robust pipelines, and scale carefully.  


## Purpose  

The goal of this project is to:  

- Transform raw crime data into a clean, structured dataset  
- Extract meaningful patterns across regions, time, and space  
- Develop a defensible method to rank locations by desirability  
- Identify standout regions (undervalued, overvalued, anomalous)  
- Support stakeholder decision-making with clear, visual insights  


## Scope  

The project consists of three main components:  

- **Data Preprocessing**  
- **EDA (Exploratory Data Analysis)**  
- **Modelling (if time allows)**  


### Data Preprocessing  

Cleaning will be iterative and scalable. We start small, validate logic, then expand.  

Key tasks:  

- **Duplicates**  
  - Identify true duplicates vs legitimate repeated crimes  

- **Missing Values**  
  - Understand meaning before handling  
  - Avoid introducing bias (e.g. ASB vs crime distinctions)  

- **Data Types & Formatting**  
  - Ensure correct casting (dates, categories, numeric)  
  - Standardise naming conventions  

- **Invalid Entries**  
  - Detect impossible values and inconsistencies  

- **Outliers**  
  - Handle only after understanding structure  
  - Avoid premature removal  

We will also:  

- Build reusable cleaning pipelines  
- Store processed datasets for downstream analysis  


### EDA  

EDA will be split into three components:  


#### Cross-Sectional  

- Distribution analysis of crime types  
- Identify dominant crimes per region  
- Outcome analysis:  
  - Solved vs unsolved  
  - Regional disparities  
- Investigate skewness and transformations where appropriate  


#### Spatial  

- Map crime density across locations  
- Identify clusters (e.g. DBSCAN / KDE surfaces)  
- Generate risk surfaces  
- Explore:  
  - Crime type by geography  
  - Crime severity patterns  
- Evaluate:  
  - Distance from high-risk clusters  
  - Urban vs rural differences  


#### Time-Series  

- Monthly aggregation of crimes  
- Decompose signals (trend + seasonality via STL)  
- Statistical checks:  
  - Stationarity (ADF)  
  - Autocorrelation (ACF)  
  - Serial dependence (Ljung-Box)  
- Identify:  
  - Trends  
  - Seasonal crime patterns  
- Optional: basic forecasting  


### Models (Optional but Valuable)  

Models will enhance—not replace—EDA insights.  

Potential approaches:  

- **Clustering**  
  - Detect spatial patterns  
  - Define “safe zones” vs “risk zones”  

- **Risk Modelling**  
  - Distance-based scoring  
  - Cluster-based metrics  

- **Time-Series Models**  
  - Forecast crime trends  
  - Identify improving vs deteriorating regions  

If time is limited, a simplified ranking approach will be used.  


## Project Tasks  

### Phase 1 — Data Preparation  

1. Expand dataset (more forces + longer time horizon)  
2. Build and refine cleaning pipeline  
3. Validate assumptions (duplicates, missing values, structure)  
4. Reassess outliers once scale increases  


### Phase 2 — EDA  

1. Cross-sectional analysis  
2. Spatial analysis and mapping  
3. Time-series analysis  
4. Iteratively refine cleaning if new issues arise  


### Phase 3 — Insight Generation  

1. Construct ranking metric (risk-based)  
2. Identify:  
   - Most desirable locations  
   - Least desirable locations  
3. Select two forces for deeper investigation:  
   - Anomalies  
   - High/low risk mismatches  
   - Interesting patterns  


### Phase 4 — Optional Modelling  

1. Clustering for spatial structure  
2. Forecasting for trend insights  
3. Refine ranking methodology  


## Milestones and Deliverables  

- Cleaned dataset (versioned)  
- EDA outputs:  
  - Distribution plots  
  - Crime maps  
  - Risk surfaces  
- Ranking of locations  
- Selection of two focus forces  
- Final report (insights + recommendations)  


## Project Schedule  

The project will follow an iterative workflow:  

1. Initial cleaning (small dataset)  
2. Scaling and refinement  
3. EDA (cross-sectional → spatial → time-series)  
4. Insight generation  
5. Optional modelling  


## Requirements and Acceptance Criteria  

Success is defined by:  

- Clean, reproducible dataset  
- Clear and interpretable visualisations  
- Defensible ranking methodology  
- Actionable insights for stakeholders  
- Logical justification for selected regions  


## Budget  

No direct financial cost is associated with this project.  

Primary resources include:  

- Compute (local machine / notebook environment)  
- Time investment for analysis and iteration  
- Open-source libraries (Python, SQL, geospatial tooling)  
