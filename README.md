# Power Nap vs Coffee Effectiveness — Power BI Dashboard

## Overview

This project analyzes whether short power naps or coffee consumption leads to better cognitive performance. The dashboard is designed as a decision-support system rather than a static report. It dynamically switches between comparison mode and individual intervention analysis.

Dataset Source:
Kaggle — Power Nap vs Coffee Effectiveness Dataset

---

## Objective

Build a single-page interactive dashboard that answers:

* Which intervention improves alertness more?
* Which is safer physiologically?
* Who benefits the most?
* Under what sleep conditions does each intervention work best?

---

## Dataset Audit

**Balanced Experimental Structure**
500 participants split into Power Nap and Coffee groups enabling fair comparison.

**Pre–Post Measurement Design**
Alertness measured before and after intervention to compute true improvement.

**Multi‑Dimensional Metrics**
Includes mood, productivity, sleep baseline and side effects enabling risk‑adjusted analysis.

**Segmentation Ready**
Age, occupation and sleep duration allow behavioral pattern detection.

---

## Data Model Logic

A dynamic selector controls the dashboard state:

* No selection → Comparison view
* Power Nap selected → Deep nap analysis
* Coffee selected → Deep coffee analysis

Measures dynamically recalculate instead of filtering tables directly.

---

## Key DAX Measures

### Alertness Gain

Average improvement between before and after scores.

### Risk Adjusted Effectiveness

Alertness Gain × (1 − Side Effect Rate)

### Age Group Segmentation

Participants categorized into behavioral cohorts rather than equal numeric bins.

---

## KPIs

* Total Participants
* Alertness Gain
* Average Productivity
* Average Mood
* Average Sleep Hours
* Risk Adjusted Score

---

## Visualizations

### 1. Age Distribution (Demographics Context)

Shows population composition.

### 2. Alertness Distribution by Intervention (Box Plot)

Compares reliability and spread, not just averages.

### 3. Productivity vs Mood (Behavioral Tradeoff)

Detects cognitive stability vs stimulation patterns.

### 4. Effectiveness vs Prior Sleep (Causal Insight)

Identifies which intervention works when sleep deprived.

### 5. Side Effect Profile (Risk Comparison)

Shows physiological consequences of each intervention.

---

## Key Insight

Power naps tend to provide more stable cognitive improvement with fewer negative side effects, while coffee offers sharper but less consistent stimulation — especially sensitive to prior sleep duration.

---

## How to Use

1. Select intervention type from slicer
2. Observe KPI changes
3. Analyze behavioral and risk visuals
4. Use sleep chart to identify best recommendation scenario

---

## Tools Used

* Power BI
* DAX
* Data Modeling
* Behavioral Analytics

---

## Author

a. PowerBI: https://app.powerbi.com/groups/me/reports/5302ab00-f340-4bb2-a166-851e30b1e99a/efb3237d722aa130416e?experience=power-bi
b. Github: https://github.com/jyoti7575/Power-Nap-v-s-Coffee-Effectiveness-
c. Linkedin: https://www.linkedin.com/posts/jyotigupta-da_powerbi-dataanalytics-dashboarddesign-activity-7428000921856413696-waKc?utm_source=share&utm_medium=member_desktop&rcm=ACoAAExVrF0Bonclg9qL8pLUeG0Z3wvbFD0SGLo
