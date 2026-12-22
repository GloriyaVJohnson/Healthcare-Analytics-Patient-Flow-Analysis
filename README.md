# Healthcare Analytics – Patient Flow, Admission Trends and Satisfaction Analysis

<p align="center">
  <img src="Healthcare%20Analytics%20Project%20Banner.png" alt="Healthcare Analytics Project Banner" width="100%">
</p>

<p align="center">
  <strong>Healthcare Data Analysis | Data Cleaning | Data Quality Assessment | Patient Flow Analytics</strong>
</p>

---

## Introduction

Healthcare organisations generate substantial amounts of data through patient admissions, demographic records, department referrals, waiting times, and patient feedback. Analysing this information can help identify patterns in patient flow, understand healthcare service utilisation, and provide insights that support informed decision-making.

This project, titled **Healthcare Analytics – Patient Flow, Admission Trends and Satisfaction Analysis**, focuses on applying data analytics techniques to a healthcare dataset.

The project begins with understanding the dataset, assessing its quality, identifying inconsistencies and performing necessary data-cleaning and preprocessing activities. The prepared dataset will serve as the foundation for subsequent exploratory analysis and visualisation.

The work follows a structured approach, with particular attention to data accuracy, consistency, documentation and preservation of original information.

## Project Overview

The project uses patient flow data to examine different aspects of healthcare service delivery, including patient demographics, admission patterns, departmental referrals, waiting times and satisfaction scores.

The initial phase concentrates on preparing a reliable dataset through systematic data-quality checks and documented cleaning decisions.

### Project Objectives

- Examine the structure and characteristics of the healthcare dataset.
- Identify duplicate records, missing values and inconsistent entries.
- Correct identified data inconsistencies.
- Validate date, time, numerical and categorical fields.
- Investigate missing-value distributions.
- Preserve information when reliable replacement values are unavailable.
- Maintain detailed documentation of the cleaning process.
- Prepare the dataset for further analytical investigation.
- Develop meaningful insights through subsequent analysis and visualisation.

## Dataset Description

The dataset, **Healthcare Analytics – Patient Flow Data**, was obtained from Kaggle.

| Dataset Information | Details |
|---|---|
| Dataset Name | Healthcare Analytics – Patient Flow Data |
| Dataset Contributor | Hassan Jameel Ahmed |
| Source Platform | Kaggle |
| Domain | Healthcare Analytics |
| Total Records | 9,216 |
| Original Columns | 11 |
| File Format | CSV |

**Original Dataset:**  
[Healthcare Analytics – Patient Flow Data on Kaggle](https://www.kaggle.com/datasets/hassanjameelahmed/healthcare-analytics-patient-flow-data)

### Dataset Attributes

| Field Name | Description |
|---|---|
| Patient Id | Patient identification number |
| Patient Admission Date | Date of patient admission |
| Patient Admission Time | Time of patient admission |
| Merged | Patient name information |
| Patient Gender | Gender of the patient |
| Patient Age | Age of the patient |
| Patient Race | Patient race category |
| Department Referral | Department referred to |
| Patient Admission Flag | Patient admission status |
| Patient Satisfaction Score | Patient satisfaction rating |
| Patient Waittime | Patient waiting time |

## Tools and Technologies

The following tools and techniques were used during the current project stage.

**Microsoft Excel**
- Data inspection and preparation
- Excel formulas and functions
- Sorting and filtering
- Conditional Formatting
- Duplicate value assessment
- Date and time formatting
- Numerical and categorical verification
- Data cleaning documentation

**GitHub**
- Project repository management
- Dataset and documentation storage
- Project version tracking
- Presentation of project progress

## Data Cleaning Methodology

Data cleaning was performed systematically to improve the consistency, reliability and usability of the dataset.

The original dataset was preserved separately, and identified issues were examined before any modifications were made. Each cleaning decision was based on the available information and documented in the Excel workbook.

### Data Cleaning and Verification Activities

**i) Initial Dataset Assessment**

Examined the dataset structure, column headers, total record count and available fields to understand the information contained in the dataset.

**ii) Duplicate Record Assessment**

Checked the entire dataset for duplicate records. No duplicate records were identified. Patient ID uniqueness was also verified separately.

**iii) Missing Value Investigation**

Used Excel functions, including `COUNTBLANK`, `COUNTIF`, and `COUNTIFS`, to identify and investigate missing-value indicators.

Department Referral and Patient Satisfaction Score received particular attention because of their substantial missing-value counts.

**iv) Gender Data Correction**

Identified an inconsistent spelling, `Femaleemale`, in the Patient Gender column. Seventeen affected entries were corrected to `Female`. The corrected column was subsequently verified.

**v) Date Format Verification**

Used the `ISNUMBER` function to verify that admission date values were recognised by Excel as valid numeric date values. Applied a consistent Short Date display format.

**vi) Time Format Verification**

Verified admission time values using Excel functions and applied a consistent 12-hour time display format with AM/PM.

**vii) Numerical Data Validation**

Examined Patient Age, Patient Waittime, and Patient Satisfaction Score to verify their numerical characteristics and observed ranges.

**viii) Data Type and Category Verification**

Reviewed text-based fields and examined categorical consistency in Patient Gender, Patient Race, Department Referral, and Patient Admission Flag. Valid categories were retained.

**ix) Patient Name Field Review**

Examined the column originally labelled `Merged`. The values contained patient name information, with no blank entries identified. The header was renamed to `Patient Name` in the cleaned worksheet only.

**x) Final Data Quality Verification**

Rechecked missing-value counts, record count and column headers to ensure that the cleaning process had not resulted in unintended data loss.

A total of 9,216 records were retained.

## Data Quality Assessment and Findings

The data-quality assessment identified several important characteristics of the dataset.

### Summary of Data Quality Checks

| Data Quality Check | Findings | Action Taken |
|---|---|---|
| Duplicate Records | No duplicate records identified | No deletion required |
| Patient ID | No duplicate IDs detected | Identifiers preserved |
| Patient Gender | 17 inconsistent entries | Corrected to Female |
| Department Referral | 5,400 entries recorded as `None` | Retained |
| Patient Satisfaction Score | 6,699 blank values | Retained |
| Patient Admission Date | Valid date values verified | Consistent date format applied |
| Patient Admission Time | Valid time values verified | Consistent time format applied |
| Patient Age | Numeric whole-number values | Verified |
| Patient Waittime | Numeric whole-number values | Verified |
| Patient Satisfaction Score | Available scores between 0 and 10 | Verified |

### Missing Value Investigation

Missing-value investigation was conducted to understand the distribution of incomplete information.

| Field | Missing Entries | Percentage | Treatment |
|---|---:|---:|---|
| Department Referral | 5,400 | 58.59% | Retained as `None` |
| Patient Satisfaction Score | 6,699 | 72.69% | Blank values retained |

The missing-value distribution was further examined using Patient Admission Flag.

**Department Referral**

| Admission Status | Records |
|---|---:|
| Admission | 2,736 |
| Not Admission | 2,664 |
| Total | 5,400 |

**Patient Satisfaction Score**

| Admission Status | Records |
|---|---:|
| Admission | 3,377 |
| Not Admission | 3,322 |
| Total | 6,699 |

The missing department information was retained because the correct referral department could not be reliably inferred. Similarly, missing satisfaction scores were not replaced with estimated values.

This approach avoids introducing unsupported information into the dataset.

### Numerical Range Verification

The numerical fields were examined using Excel's `MIN` and `MAX` functions.

| Field | Minimum | Maximum |
|---|---:|---:|
| Patient Age | 1 | 79 |
| Patient Waittime | 10 | 60 |
| Patient Satisfaction Score | 0 | 10 |

For Patient Satisfaction Score, the range represents the available numerical values; blank entries were preserved.

### Categorical Consistency Verification

The following categorical fields were examined:

| Field | Verification Findings |
|---|---|
| Patient Gender | Two categories: Male and Female |
| Patient Race | Seven distinct categories |
| Department Referral | Seven department categories and `None` |
| Patient Admission Flag | Admission and Not Admission |

No additional category changes were made where the existing values were considered valid.

## Preliminary Data Transformation

In addition to the core data-cleaning activities, three supplementary analytical fields were created in the cleaned worksheet.

| Additional Field | Transformation | Purpose |
|---|---|---|
| Admission Month | Extracted from admission date | Monthly admission analysis |
| Admission Day | Extracted as weekday | Weekday-based admission analysis |
| Patient Age Group | Categorised using age ranges | Patient age-group analysis |

These fields were created using Excel formulas and populated across all 9,216 records.

They provide a foundation for subsequent analysis and are documented separately from the core cleaning activities.

## Excel Workbook Structure

The Excel workbook is organised into four worksheets to maintain a structured and traceable workflow.

| Worksheet | Description |
|---|---|
| Source_Data | Preserves the original dataset |
| Data_Quality_Check | Contains data-quality assessment and verification |
| Cleaned_Data | Contains the prepared dataset and additional analytical fields |
| Cleaning_Documentation | Records the complete cleaning and transformation process |

### Cleaning Documentation

The `Cleaning_Documentation` worksheet contains 28 documented steps.

Each step records:

- Step number and column name
- Issue identified
- Verification method
- Initial findings
- Action taken
- Reason for the action
- Final result
- Completion status

This documentation provides a traceable record of the decisions and verification activities performed throughout the project.

## Conclusion

The initial phase of this project focused on understanding, assessing, cleaning and preparing the healthcare dataset for further analysis.

The assessment identified missing information, an inconsistent gender entry and several areas requiring data validation. The identified gender inconsistency was corrected, numerical and categorical fields were examined, and the original record count was preserved.

Missing department referrals and satisfaction scores were retained rather than replaced with unsupported assumptions. All cleaning decisions and verification activities were documented in the Excel workbook.

The resulting dataset provides a structured foundation for the next stages of the project, while maintaining transparency and traceability throughout the data preparation process.

## Future Scope

Following university project approval, the project is planned to progress through the following stages:

**i) Exploratory Data Analysis**

Examine the distribution, relationships and patterns within the prepared dataset.

**ii) Patient Admission Trend Analysis**

Investigate admission patterns across months, weekdays and other relevant dimensions.

**iii) Patient Demographic Analysis**

Explore patient distribution by age group, gender and race.

**iv) Department Referral Analysis**

Examine referral patterns across the available departments.

**v) Patient Waiting-Time Analysis**

Investigate waiting-time distributions and differences across relevant patient groups.

**vi) Patient Satisfaction Analysis**

Explore available satisfaction scores and their relationship with other patient-related variables, while accounting for missing information.

**vii) Data Visualisation and Dashboard Development**

Develop meaningful visualisations and an interactive dashboard to communicate the analytical findings.

**viii) Final Project Documentation**

Present the analysis, findings, limitations, and conclusions in a structured final report.

These activities are planned for subsequent project stages and will proceed after the required university approval.

## Repository Contents

The repository currently contains the following project files:

| File | Description |
|---|---|
| `Healthcare_Analytics_Patient_Flow_Cleaned_Data.xlsx` | Excel workbook containing source data, quality checks, cleaned data, and cleaning documentation |
| `Healthcare Analytics Project Banner.png` | Project infographic |
| `healthcare_analytics_patient_flow_data.csv` | Original Kaggle dataset |
| `README.md` | Project overview and documentation |

## Acknowledgement

The dataset used in this project was obtained from Kaggle and is attributed to its contributor, Hassan Jameel Ahmed.

The project is undertaken as part of an academic data analytics programme, with an emphasis on applying data preparation and analytical techniques to the healthcare domain.

---

<p align="center">
  <strong>Healthcare Analytics – Patient Flow, Admission Trends and Satisfaction Analysis</strong>
  <br>
  Current Project Stage: Data Cleaning and Preprocessing
</p>
