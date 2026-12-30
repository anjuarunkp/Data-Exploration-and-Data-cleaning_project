# Software Package Risk Analysis Using Python

## Project Overview

Open-source software packages are widely used in modern software development. However, known vulnerabilities, outdated releases, limited maintainer support, deprecation and unavailable repository information can introduce potential risks.

This project aims to analyse open-source software packages from the npm and PyPI ecosystems to identify potential software dependency risks using Python and data analytics techniques.

The current phase of the project focuses on data cleaning, preprocessing, standardization and validation to prepare a reliable dataset for further analysis.

## Dataset

**Data Source:** [Open Dependency Risk – GitHub](https://github.com/ConorsCode/open-dependency-risk/tree/main/data)

**Dataset:** `packages.csv`

| Dataset Information | Details |
|---|---|
| Original number of rows | 2,563 |
| Original number of columns | 15 |
| Cleaned package records | 1,500 |
| npm packages | 1,000 |
| PyPI packages | 500 |
| Data collection date | 18 December 2026 |

## Project Objectives

- Clean and preprocess software package information.
- Identify and handle missing and invalid records.
- Analyse known software vulnerabilities.
- Examine package release inactivity and maintenance-related risks.
- Compare risk patterns across npm and PyPI ecosystems.
- Identify packages with multiple recorded risk factors.
- Generate meaningful visualizations and insights.

## Tools and Technologies

- Python
- Pandas
- NumPy
- Jupyter Notebook
- GitHub

## Dataset Description

| Column | Description |
|---|---|
| ecosystem | Package ecosystem (npm or PyPI) |
| name | Software package name |
| found | Whether the package was successfully located |
| latestVersion | Latest package version recorded |
| description | Description of the software package |
| license | Package licence information |
| repositoryUrl | Source code repository URL |
| weeklyDownloads | Number of weekly downloads |
| publishedAt | Latest recorded package release date |
| deprecated | Package deprecation status |
| deprecationReason | Reason for package deprecation |
| vulnerabilityCount | Number of recorded vulnerabilities |
| vulnerabilityIds | Identifiers of recorded vulnerabilities |
| riskFlags | Potential risk indicators |
| scrapedAt | Date and time of data collection |

## Project Workflow

### 1. Data Import and Initial Inspection

- Imported the CSV dataset using Pandas.
- Examined dataset dimensions, column names and data types.
- Identified unique values and categorical distributions.
- Calculated missing value counts and percentages.

### 2. Identification of Invalid Records

The original dataset contained 2,563 rows, including records with invalid ecosystem values.

Further investigation revealed that several lengthy licence descriptions were distributed across multiple rows, resulting in fragmented and misplaced package information.

- Identified valid npm and PyPI package records.
- Examined 1,063 invalid or fragmented rows before exclusion.
- Recovered relevant package information from misplaced records.
- Retained 1,500 valid software package records.

### 3. Data Recovery

During data cleaning, several important issues were identified and corrected.

#### Package Name Recovery

The npm package named `nan` was incorrectly interpreted as a missing value by Pandas.

The original package name was recovered by reading the dataset with default missing-value interpretation disabled.

#### Recovery of Misplaced Package Information

The records corresponding to `scipy` and `matplotlib` contained incomplete information due to fragmented licence descriptions.

Relevant information was recovered from subsequent rows, including:

- Repository URLs
- Publication dates
- Deprecation status
- Vulnerability counts
- Vulnerability identifiers, where available
- Risk flags, where available
- Data collection timestamps

A total of 12 missing field values were recovered across these two packages. The complete fragmented licence descriptions were not reconstructed.

### 4. Missing Value Treatment

Missing values were handled based on the meaning and characteristics of each column rather than applying a single replacement method.

| Column | Treatment |
|---|---|
| description | No description available |
| license | Unknown |
| repositoryUrl | Unknown |
| weeklyDownloads | Missing numerical values retained |
| deprecationReason | Not Applicable for non-deprecated packages |
| vulnerabilityIds | No Known Vulnerabilities when vulnerability count is zero |
| riskFlags | No Risk Flags Recorded |

#### Weekly Download Analysis

A systematic pattern was identified in the missing weekly download values.

| Ecosystem | Total Packages | Available | Missing | Missing Percentage |
|---|---:|---:|---:|---:|
| npm | 1,000 | 499 | 501 | 50.10% |
| PyPI | 500 | 0 | 500 | 100.00% |
| Total | 1,500 | 499 | 1,001 | 66.73% |

Missing download values were intentionally retained because replacing them with zero, mean or median values could introduce misleading results.

The exact reason for this missing-data pattern was not established.

### 5. Data Type Conversion

Relevant columns were converted into appropriate data types to support numerical, categorical and time-based analysis.

| Column | Converted Data Type |
|---|---|
| weeklyDownloads | Float |
| vulnerabilityCount | Integer |
| publishedAt | Datetime (UTC) |
| scrapedAt | Datetime (UTC) |
| deprecated | Boolean |
| found | Boolean |

### 6. Duplicate Detection

Duplicate checks were performed using:

- All dataset columns.
- A combination of ecosystem and package name.

No exact duplicate records were identified.

### 7. Licence Standardization

Different naming conventions for equivalent licence categories were identified and standardized.

Examples include:

| Original Licence Name | Standardized Licence Name |
|---|---|
| MIT License | MIT |
| Apache 2.0 | Apache-2.0 |
| Apache License 2.0 | Apache-2.0 |
| Apache License, Version 2.0 | Apache-2.0 |
| Apache 2 | Apache-2.0 |
| BSD License | BSD |
| BSD 3-Clause License | BSD-3-Clause |

#### Standardization Results

| Licence | Before | After |
|---|---:|---:|
| MIT | 949 | 979 |
| Apache-2.0 | 191 | 217 |
| BSD-3-Clause | 90 | 97 |
| BSD | 14 | 27 |

A separate column was created to preserve the original licence information.

Distinct licence variants and multiple-licence combinations were retained separately. Some lengthy licence descriptions were also retained for future examination.

### 8. Data Validation and Consistency Checks

Several validation checks were performed to ensure data quality and internal consistency.

| Validation Check | Inconsistent Records |
|---|---:|
| Negative numerical values | 0 |
| Fractional download counts | 0 |
| Fractional vulnerability counts | 0 |
| Publication date later than collection date | 0 |
| Vulnerability count and risk flag mismatch | 0 |
| Deprecation status and risk flag mismatch | 0 |
| Repository availability and risk flag mismatch | 0 |
| Vulnerability count and vulnerability ID count mismatch | 0 |
| Unexpected risk flag categories | 0 |

No inconsistencies were identified in the completed validation checks.

### 9. Additional Columns Created

| Column | Purpose |
|---|---|
| DownloadStatus | Categorizes download information as Available or Missing |
| StandardizedLicense | Stores standardized licence names while preserving the original information |

Additional analytical features will be created during exploratory data analysis and visualization wherever required.

## Preliminary Findings

### Distribution of Recorded Risk Flags

Five distinct risk flags were identified in the cleaned dataset.

| Risk Flag | Number of Packages | Percentage |
|---|---:|---:|
| single-maintainer | 475 | 31.67% |
| stale | 334 | 22.27% |
| has-known-vulns | 307 | 20.47% |
| no-repository | 87 | 5.80% |
| deprecated | 8 | 0.53% |

A package can have multiple risk flags. Therefore, these categories are not mutually exclusive.

### Overall Risk Flag Distribution

| Category | Packages | Percentage |
|---|---:|---:|
| At least one recorded risk flag | 916 | 61.07% |
| No recorded risk flags | 584 | 38.93% |
| Total | 1,500 | 100% |

### Initial Observations

- Single-maintainer is the most frequently recorded risk flag.
- Release inactivity is the second most frequently recorded risk flag.
- Known vulnerabilities are recorded for 307 packages.
- Eight packages are marked as deprecated.
- MIT is the most common standardized licence category.
- Weekly download information is unavailable for all PyPI packages in the dataset.
- No exact duplicates or inconsistencies were identified in the completed validation checks.

## Dataset Limitations

- Weekly download information is missing for 66.73% of the packages.
- Download-based analysis must be limited to available observations.
- Some lengthy licence descriptions require further examination.
- Recorded vulnerabilities may not necessarily affect the latest package version.
- The absence of recorded risk flags does not guarantee that a package is completely safe.
- The analysis represents package information recorded at the time of data collection and does not reflect real-time package status.

## Current Project Status

- [x] Data import
- [x] Initial data inspection
- [x] Missing value identification
- [x] Invalid record investigation
- [x] Data recovery
- [x] Missing value treatment
- [x] Data type conversion
- [x] Duplicate detection
- [x] Common licence standardization
- [x] Data validation and consistency checks
- [ ] Additional feature engineering
- [ ] Exploratory data analysis
- [ ] Data visualization
- [ ] Software package risk assessment
- [ ] Final insights and recommendations

## Future Scope

The next phase of the project will focus on:

- Comparing risk patterns between npm and PyPI.
- Analysing vulnerability distributions.
- Identifying packages with high recorded vulnerability counts.
- Examining package release inactivity.
- Analysing relationships between available download counts and risk indicators.
- Identifying packages with multiple risk flags.
- Developing transparent risk classification criteria.
- Creating meaningful visualizations and actionable insights.

## Conclusion

The data cleaning and validation phase successfully transformed a fragmented dataset into a structured dataset containing 1,500 software packages.

Careful investigation, recovery of misplaced information, context-based missing value treatment and consistency validation were performed to improve data quality while preserving important information.

The cleaned dataset provides a foundation for further exploratory data analysis, visualization and software dependency risk assessment.

## Author

**Dr. Anju K. Joshi**

Data Analytics | Python | Data Cleaning | Exploratory Data Analysis

**GitHub:** [anjuarunkp](https://github.com/anjuarunkp)
