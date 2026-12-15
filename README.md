Drug Labels and Side Effects Analysis

Power BI Data Analytics Mini Project

PART 1: PROJECT OVERVIEW

1. Project Overview

This project focuses on analyzing pharmaceutical drug information using Microsoft Excel and Power BI. The analysis covers drug details, manufacturers, drug classes, approval status, side effects, severity levels, contraindications, dosage, and pricing.

The project includes data inspection, data preprocessing, DAX calculations, KPI cards, and five Power BI dashboard pages.

2. Dataset Information

* Dataset Name: Drug Labels and Side Effects Dataset
* Source: Kaggle
* Total Records: 1,437 rows
* Total Attributes: 15 columns
* Tools Used: Microsoft Excel and Microsoft Power BI

3. Dataset Attributes

Attribute	Description
Drug Name	Name of the drug
Manufacturer	Drug manufacturing company
Approval Year	Year of approval
Drug Class	Category of the drug
Indications	Medical uses of the drug
Side Effects	Reported side effects
Dosage mg	Drug dosage
Administration Route	Method of administration
Contraindications	Conditions where the drug should not be used
Warnings	Drug warning information in the source dataset
Price USD	Drug price in USD
Batch Number	Drug batch identification
Expiry Date	Expiration date
Side Effect Severity	Severity classification
Approval Status	Drug approval status

4. Data Preprocessing Using Microsoft Excel

4.1 Data Inspection

* Inspected the dataset structure.
* Checked column names and data types.
* Verified the total number of rows and columns.
* Reviewed numerical and categorical attributes.

4.2 Duplicate Record Handling

* Checked duplicate records in the dataset.
* No duplicate records were found during the initial check.

4.3 Missing Value Identification and Handling

* Reviewed the dataset for blank and missing values.
* Checked numerical and categorical columns separately.

4.4 Numerical Missing Value Handling

* Reviewed numerical attributes such as Dosage mg, Price USD, and Approval Year.
* Specific replacement or imputation actions were not recorded.

4.5 Categorical Missing Value Handling

* Reviewed categorical attributes such as Drug Class, Manufacturer, Administration Route, and Approval Status.
* Specific replacement actions were not recorded.

4.6 Invalid Value Identification and Treatment

* Reviewed numerical and date formats.
* Checked the dataset for data consistency.
* Specific invalid-value corrections were not recorded.

PART 2: DAX FORMULAS

The following six DAX measures were created in Power BI for calculating important project metrics.

1. Total Side Effects

Total Side Effects =
COUNTA('Drug Labels and Side Effects Dataset'[Side Effects])

2. High Risk Drugs

High Risk Drugs =
CALCULATE(
    COUNT('Drug Labels and Side Effects Dataset'[Drug Name]),
    'Drug Labels and Side Effects Dataset'[Side Effect Severity] = "Severe"
)

3. Total Contraindications

Total Contraindications =
COUNTA('Drug Labels and Side Effects Dataset'[Contraindications])

4. Total Drugs

Total Drugs =
COUNT('Drug Labels and Side Effects Dataset'[Drug Name])

5. Total Manufacturers

Total Manufacturers =
DISTINCTCOUNT('Drug Labels and Side Effects Dataset'[Manufacturer])

6. Total Drug Classes

Total Drug Classes =
DISTINCTCOUNT('Drug Labels and Side Effects Dataset'[Drug Class])

Note: Average Drug Price and Average Dosage were calculated using Power BI’s built-in Average aggregation in the visuals. They were not created as separate DAX measures.

PART 3: POWER BI DASHBOARD OVERVIEW

The project contains five dashboard pages.

Dashboard 1: Drug Overview Analysis

KPI Cards

* Total Drugs
* Total Manufacturers

Visualizations

* Drug Class Distribution – Donut Chart
* Approval Status – Donut Chart
* Drugs Approved by Year – Clustered Column Chart
* Administration Route – Clustered Bar Chart

Dashboard 2: Side Effects Analysis

KPI Card

* Total Side Effects

Visualizations

* Side Effect Severity Distribution – Donut Chart
* Most Common Side Effects – Clustered Bar Chart
* Side Effects by Drug Class – Clustered Column Chart
* Contraindications Analysis

Dashboard 3: Drug Safety & Performance Analysis

KPI Cards

* Average Drug Price
* Average Dosage

Visualizations

* Average Price by Drug Class – Clustered Column Chart
* Average Dosage by Drug Class – Clustered Bar Chart
* Drug Expiry Date Analysis
* Manufacturer Analysis
* Drug Approval Status & Safety – Donut Chart

Dashboard 4: Drug Safety & Risk Analysis

KPI Cards

* High Risk Drugs
* Total Contraindications
* Total Drugs

Visualizations

* Side Effect Severity by Drug Class – Clustered Column Chart
* Contraindications by Drug Class – Clustered Bar Chart
* Drug Severity Distribution – Donut Chart

Dashboard 5: Drug Market & Manufacturer Analysis

KPI Cards

* Total Manufacturers
* Average Drug Price
* Total Drug Classes

Visualizations

* Average Drug Price by Manufacturer – Clustered Bar Chart
* Drug Class Distribution by Manufacturer – Clustered Column Chart
* Average Drug Price by Drug Class – Clustered Column Chart
* Drug Approval Records by Manufacturer – Clustered Column Chart

PART 4: DASHBOARD FEATURES

* Five-page Power BI dashboard report.
* KPI cards for displaying important metrics.
* Donut charts for categorical distributions.
* Clustered bar charts for comparisons.
* Clustered column charts for category analysis.
* Dashboard titles, labels, and visual formatting.

Interactive Dashboard Features

* Visual-based data exploration.
* Category selection within charts.
* Power BI visual interaction and filtering where enabled.

PART 5: DATA ANALYSIS & INSIGHTS

Key Insights Explored

* Distribution of drugs across different drug classes.
* Drug approval status distribution.
* Drug approval records across years.
* Distribution of administration routes.
* Side effect severity categories.
* Side effects across different drug classes.
* Contraindication records across drug classes.
* Average drug price and dosage comparisons.
* Manufacturer-level drug record comparisons.
* Drug pricing patterns across manufacturers and drug classes.

PART 6: TOOLS & TECHNOLOGIES USED

* Microsoft Excel: Dataset inspection and initial preprocessing.
* Microsoft Power BI Desktop: Dashboard development and visualization.
* DAX: Data Analysis Expressions for creating measures.
* Kaggle: Dataset source.

PART 7: PROJECT OUTCOME

* Analyzed a pharmaceutical dataset containing 1,437 records and 15 attributes.
* Performed initial data inspection and duplicate checking.
* Created six DAX measures.
* Developed five Power BI dashboard pages.
* Used KPI cards and multiple chart visualizations.
* Presented drug, side-effect, safety, pricing, and manufacturer analysis in one Power BI report.

POWER BI ACHIEVEMENTS

* Created a five-page dashboard report.
* Developed KPI cards.
* Created six DAX measures.
* Used different chart types for data analysis.
* Compared drug classes, manufacturers, pricing, and severity categories.
* Organized analytical information into dashboard pages.

CONCLUSION

This mini project demonstrates the use of Microsoft Excel and Power BI for pharmaceutical dataset analysis. It combines data inspection, preprocessing, DAX calculations, KPI development, and dashboard visualization to explore drug information, side effects, safety classifications, pricing, and manufacturer patterns.

SKILLS DEMONSTRATED

* Data Inspection
* Data Cleaning Fundamentals
* Data Preprocessing
* Microsoft Excel
* Microsoft Power BI
* DAX Measures
* KPI Development
* Data Visualization
* Dashboard Design
* Data Analysis
* Analytical Thinking

PROJECT DETAILS

Project Title: Drug Labels and Side Effects Analysis
Project Type: Data Analytics Mini Project
Dataset Source: Kaggle
Dataset Size: 1,437 Rows × 15 Columns
Dashboard Pages: 5
DAX Measures Created: 6
Tools: Microsoft Excel, Power BI Desktop
