# Spatial Susceptibility Mapping of Boreal Forest Fires: Insights from Quebec’s Historical and Future Trends (1980-2050)

## Overview

This repository presents a spatial machine learning framework for forest fire susceptibility mapping and future risk projection across Quebec’s boreal forests.

The study integrates 40 years of historical fire records (1980–2020) with environmental, ecological, and meteorological variables to model current and future fire susceptibility under climate change scenarios (RCP 4.5 and RCP 8.5) over the period 2021–2050.

A Random Forest (RF) model is used to identify key fire drivers and generate high-resolution susceptibility maps to support wildfire risk management, climate adaptation planning, and resource allocation.

## Research Motivation

Forest fires are increasingly frequent and severe due to climate change, posing major risks to:

Ecosystems and biodiversity
Human infrastructure and settlements
Carbon storage and climate regulation
Forest-based economies

Accurate spatial prediction of fire susceptibility is essential for:

Early risk identification
Prevention strategies
Emergency planning
Sustainable forest management

## Research Objectives

The main objectives of this study are to:

Map historical and future forest fire susceptibility in Quebec.
Identify key environmental drivers of fire occurrence.
Evaluate the impact of climate change scenarios on fire risk.
Develop predictive models using machine learning.
Generate spatially explicit fire susceptibility maps (1980–2050).
Support proactive forest management and climate adaptation strategies.

## Study Area

📍 Boreal Forest Region of Quebec, Canada

This region is characterized by:

Extensive forest cover
High ecological sensitivity
Strong climate variability
Increasing wildfire exposure

## Data Sources

### 🔥 Historical Fire Data (1980–2020)
Fire occurrence records
Spatial fire distribution
Training and validation dataset construction

### 🌦 Climate Variables
Temperature
Precipitation
Climate projections under:
RCP 4.5
RCP 8.5

### 🔥 Fire Weather Index (FWI)

The Fire Weather Index was computed using:

BioSIM software
Interpolated using ArcGIS Pro

FWI represents fire risk based on meteorological conditions.

### 🌿 Environmental Variables
Live biomass
Dead biomass
Vegetation structure
Ecological conditions
Topographic features

## Methodology
🌲 Random Forest (RF) Model

A supervised machine learning model used for classification of fire susceptibility.

Strengths
Handles nonlinear relationships
Robust to noisy data
Captures complex interactions
High predictive performance

## Model Evaluation

The Random Forest model was evaluated using:

Metric	Description
ROC-AUC	Discrimination ability
FoM	Figure of Merit
F1 Score	Classification balance
Results
Model Performance
Metric	Value
ROC-AUC	0.895
FoM	0.808
F1 Score	0.894

## Key Findings
🔥 Most Important Fire Drivers
Factor	Contribution
Fire Weather Index (FWI)	21.8%
Live Biomass	14.28%
Dead Biomass	11.35%

These results highlight the dominant role of both meteorological conditions and fuel availability in controlling wildfire susceptibility.


Climate Change Impact
Future Projections (2021–2050)
No clear increasing or decreasing trend in fire susceptibility was observed.
Spatial patterns remained relatively stable across time.
Both climate scenarios (RCP 4.5 and RCP 8.5) showed similar outcomes.

Key Insight

📌 Despite climate change pressures, fire susceptibility patterns in Quebec’s boreal forests remain spatially stable, suggesting that local environmental conditions and fuel structure are stronger drivers than scenario-driven climate variability at this scale.

## Fire Susceptibility Mapping

The study produced:

🗺 Spatial Outputs
Historical fire susceptibility maps
Current risk classification maps
Future projections (2050)
Scenario comparison maps (RCP 4.5 vs RCP 8.5)
Fire Risk Classes

Interpretation
Fire risk is strongly spatially clustered.
High-risk zones align with areas of dense biomass and high FWI.
Large portions of Quebec’s boreal forest remain moderately susceptible.
Stable spatial patterns suggest persistent structural drivers of fire risk.

## Applications
### 🔥 Wildfire Management
Fire risk zoning
Early warning systems
Emergency preparedness

### 🌲 Forest Management
Sustainable forestry planning
Fuel load assessment
Ecosystem protection

### 🌍 Climate Adaptation
Long-term risk assessment
Scenario-based planning
Climate resilience strategies

## Scientific Contributions
Integration of 40 years of fire history with machine learning for susceptibility modeling.
Development of spatially explicit wildfire risk maps for Quebec boreal forests.
Quantification of key fire drivers including FWI and biomass variables.
Evaluation of future fire risk under climate change scenarios (RCP 4.5 and 8.5).
Demonstration of stable fire susceptibility patterns despite climate variability.
Decision-support framework for wildfire risk mitigation and planning.
