# JMU ENGR 315 Phase 0 Project Proposal

**Project Title:** How Concrete Mix Design and Curing Affect Compressive Strength  
**Team Name:** Team 31  
**Team Members:** Dylan Wagner, Mitchell Kim

> Transcribed from the original submitted proposal PDF. The proposal lists Team 31; the later project repository identifies the team as Team 33. The proposal's original team number and planned/example values have been retained. See the final report for measured results.

## 1. Motivation and Dataset

Concrete compressive strength is important for structural design, material selection, and construction scheduling. Our team wants to investigate how concrete ingredients and curing time relate to measured strength. This project interests us because it connects engineering materials to computational methods we can implement in Python, including data fitting and statistical testing.

We selected the UCI Concrete Compressive Strength dataset, compiled by I-Cheng Yeh from laboratory tested concrete mixtures. The dataset contains 1,030 records of concrete compressive strength (MPa). The information was collected to study and model how mixture composition and age relate to concrete strength. The dataset is publicly available, relatively small, and has no reported missing values. Its spreadsheet file can be converted to CSV for straightforward Python analysis.

Dataset source and download: https://archive.ics.uci.edu/dataset/165/concrete+compressive+strength

## 2. Five Candidate Research Questions

1. How does curing age relate to compressive strength?
2. How does water-to-cement ratio relate to compressive strength?
3. How does the average strength of 28-day concrete containing fly ash compare with concrete without fly ash?
4. Which mixture ingredient has the strongest statistical association with compressive strength?
5. How does curing humidity relate to compressive strength?

## 3. Dataset Question Comparison

| Question | Dataset features | Can answer? |
|---|---|---|
| Curing age versus strength | Age; Strength | Yes |
| Water-to-cement ratio versus strength | Water; Cement; Strength | Yes |
| Fly ash comparison at 28 days | Fly Ash; Age; Strength | Yes |
| Strongest ingredient association | Seven ingredient columns; Strength | Yes |
| Curing humidity versus strength | Humidity not recorded | No |

## 4. Selected Questions, Planned Analyses, and Expected Results

### Question 1 - Curing age versus strength

We will create a scatter plot with curing age (days) on the x axis and compressive strength (MPa) on the y axis. We expect strength to generally increase with age, with gains becoming smaller over time. The relationship is directly testable because both variables are recorded. Differences in mixture composition may cause scatter in the results.

| Age (Days) | Strength (MPa) |
|---:|---:|
| 1 | 9 |
| 3 | 17 |
| 7 | 25 |
| 14 | 33 |
| 28 | 39 |
| 56 | 44 |
| 90 | 47 |
| 120 | 49 |
| 180 | 51 |

Figure 1. Concrete Curing Age vs. Compressive Strength

### Question 2 - Water to cement ratio versus strength

For each record, we will divide water content (kg/m^3) by cement content (kg/m^3) to obtain a unitless water to cement ratio. We will graph this ratio on the x axis and compressive strength (MPa) on the y axis. We expect a negative association, in which higher ratios generally correspond to lower strength.

| Ratio | Strength (MPa) |
|---:|---:|
| 0.3 | 63 |
| 0.35 | 55 |
| 0.4 | 58 |
| 0.45 | 48 |
| 0.5 | 43 |
| 0.55 | 46 |
| 0.6 | 35 |
| 0.65 | 32 |
| 0.7 | 36 |
| 0.75 | 26 |
| 0.8 | 24 |
| 0.85 | 20 |

Figure 2. Water-to-Cement Ratio vs. Compressive Strength

### Question 3 - Fly ash versus no fly ash at 28 days

We will select records with a curing age of 28 days and divide them into groups with no fly ash (0 kg/m^3) and some fly ash (greater than 0 kg/m^3). We will compare compressive strength (MPa) between groups and their correlation. We expect the group averages may differ, but we cannot predict the direction confidently before analysis.

| Group | Strength |
|---|---:|
| No fly ash (0 kg/m³) | 36 |
| Fly ash (>0 kg/m³) | 40 |

Figure 3. Average 28-Day Compressive Strength by Fly Ash Group

## 5. Python Methods and Limitations

We plan to use pandas to import and clean the dataset, NumPy for calculations, SciPy for curve fitting and hypothesis testing, and matplotlib for labeled analysis plots. We will include reproducible Python code, results, and explanations in the final project. Because the concrete mixtures differ in several ingredients at the same time, any differences we observe will establish associations rather than prove that an individual ingredient caused the change in strength.

## Reference

Yeh, I.-C. (1998). Modeling of strength of high-performance concrete using artificial neural networks. Cement and Concrete Research, 28(12), 1797-1808.

UCI dataset DOI: https://doi.org/10.24432/C5PK67
