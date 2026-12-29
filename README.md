# Community Library Analytics Engineering Pipeline

The intermediate notebooks in `archive/` are for development reference only. The root-level notebook is the final pipeline entry point.

## Project Overview

This project develops a reusable data pipeline for a fictional community library service covering the calendar year 2025. It uses Python and pandas to process raw library data through Bronze, Silver and Gold layers, and Tableau to present the resulting business insights.

The pipeline addresses two business questions:

1. How does borrowing activity vary by month, branch and item category?
2. Which branches and item categories have higher late-return rates?

The project was developed as part of the Analytics Engineering individual assignment at the University of Warwick.

## Repository Structure

```text
.
├── library_data_pipeline.ipynb
├── README.md
├── LICENSE
└── archive/
    ├── README.md
    ├── library_pipeline_bronze_layer.ipynb
    ├── library_pipeline_silver_layer.ipynb
    ├── library_pipeline_silver_with_test.ipynb
    └── library_pipeline_gold_layer.ipynb
```

**Main notebook:** `library_data_pipeline.ipynb`

This is the final end-to-end pipeline and the main file to review and run. It contains the data generation instructions, data inspection, Bronze, Silver and Gold processing, validation checks, safe rerun checks, and Gold CSV export.

The `archive/` directory contains intermediate notebooks from earlier development stages. These are retained for reference and are not required to run the final pipeline.

## Data Generation

The dataset is generated using the course-provided Python data generator embedded in the main notebook. The student ID is used as the random seed, ensuring that the same ID reproduces the same dataset.

This project uses Variant C, in which the 2025 loan records are supplied in two separate files: `loans_2025_H1.csv` and `loans_2025_H2.csv`.

The five raw source files contain 8,100 records in total:

| Source file | Rows |
|---|---:|
| branches.csv | 8 |
| members.csv | 832 |
| items.csv | 1,200 |
| loans_2025_H1.csv | 2,834 |
| loans_2025_H2.csv | 3,226 |
| **Total** | **8,100** |

## Pipeline Design

### Bronze Layer – Raw Data Inspection

The Bronze layer loads and examines the original source data without modifying the raw records. It checks table structures, data types, missing values, duplicates, identifiers and potential data-quality issues.

The two loan files are inspected separately before being combined in the Silver layer.

### Silver Layer – Cleaning and Standardisation

The Silver layer standardises and deduplicates the source data while retaining legitimate missing values and identifiable exceptions.

The final Silver tables contain:

| Table | Rows |
|---|---:|
| branches | 8 |
| members | 800 |
| items | 1,200 |
| loans | 6,000 |

A supplementary `exceptions_audit.csv` records invalid return-date sequences and unusual fine values for review. These exceptions remain traceable rather than being silently removed from the loan records.

### Gold Layer – Business-ready Data

The Gold layer creates two analytical tables for Tableau.

| Gold table | Grain | Rows | Columns |
|---|---|---:|---:|
| monthly_borrowing | Month × branch × category × item type | 747 | 7 |
| late_returns | Branch × category | 47 | 8 |

`monthly_borrowing` supports comparisons of borrowing activity over time and across branches, categories and item types.

`late_returns` supports comparisons of valid, late and on-time returns, together with late-return rates.

For aggregated late-return rates, the calculation uses:

`SUM(late_return_count) / SUM(valid_return_count)`

This avoids taking a simple average of group-level percentages.

## Testing and Validation

Checks are included throughout the pipeline to assess data quality, table structure, uniqueness, business rules and reconciliation between layers.

The recorded test results include:

| Test | Result |
|---|---:|
| Bronze data tests | 16/16 passed |
| pytest | 9 passed |
| Silver data tests | 49/49 passed |
| Gold data tests | 20/20 passed |
| Gold CSV export and read-back | 2/2 passed |
| Safe rerun checks | 5/5 passed |

The safe rerun checks compare the outputs of a repeated pipeline run against the saved baseline to verify that the relevant tables and exception audit remain unchanged.

## Tools and Technologies

- **Python** – pipeline development and data processing
- **pandas** – data cleaning, transformation and aggregation
- **pytest** – automated testing
- **Jupyter Notebook** – documenting and running the pipeline
- **GitHub** – version control and project documentation

## How to Run

1. Open `library_data_pipeline.ipynb` in a Jupyter-compatible environment.
2. Ensure Python and the required packages, including pandas and NumPy, are available.
3. Run the notebook cells in order.
4. Enter the same student ID used to generate the original dataset when prompted.
5. Review the generated data dictionary and source data.
6. Continue through the Bronze, Silver and Gold sections.
7. Review the validation and safe rerun outputs.
8. Export the Gold tables for use in Tableau.
