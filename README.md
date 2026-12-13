# WISE — Wildlife Intelligence & Safety Explorer

### Aircraft Damage Risk Assessment and Mitigation Prioritization in U.S. Aviation Using FAA Wildlife Strike Data

![Python](https://img.shields.io/badge/Python-Analytics-3776AB)
![Machine Learning](https://img.shields.io/badge/ML-Random%20Forest-0D9488)
![Dashboard](https://img.shields.io/badge/Dashboard-Plotly-337AB7)
![Data Source](https://img.shields.io/badge/Data-FAA%20NWSD-D97706)

**Enterprise Analytics (ISYS6933003) — Individual Final Project**

| Information | Details |
|---|---|
| Name | Godeliva Jemima Rudito |
| Student ID | 2802458440 |
| Class | LA18 |
| University | BINUS University |
| Lecturer | Richard Wiputra |

## 1. Project Overview

WISE is an enterprise analytics and decision-support project designed to assess aircraft damage risk associated with reported wildlife strikes and support mitigation resource prioritization in U.S. aviation. Using the original Federal Aviation Administration (FAA) National Wildlife Strike Database, WISE integrates descriptive, predictive, and prescriptive analytics to help airport safety managers identify historical risk patterns, estimate conditional aircraft damage probabilities, and prioritize additional wildlife hazard mitigation resources.

## 2. Interactive Dashboard

### [Explore the WISE Interactive Dashboard](https://godelivajemima.github.io/uas-2802458440-wise/dashboard/dashboard.html)

The publicly accessible dashboard integrates three analytical components:

- **Descriptive Intelligence:** Historical damage trends, interactive year filters, KPI cards, wildlife size and flight phase comparisons.
- **Predictive Intelligence:** Machine learning model comparison, feature importance, and predicted damage probabilities.
- **Prescriptive Intelligence:** Risk-based mitigation priorities and an interactive what-if simulator.

The dashboard is implemented using HTML, CSS, JavaScript, and Plotly. All required visualization data and JavaScript libraries are embedded within the HTML file, allowing standalone access without a backend server.

## 3. Key Business Questions

| Analytics Type | Key Business Question |
|---|---|
| Descriptive | Which characteristics of reported wildlife strikes are associated with the highest aircraft damage risk? |
| Predictive | What is the probability of aircraft damage given the characteristics of a reported wildlife strike? |
| Prescriptive | How should airport management prioritize wildlife strike mitigation resources based on predicted aircraft damage risk? |

## 4. Dataset Description

**Dataset:** FAA National Wildlife Strike Database (NWSD)

**Provider:** Federal Aviation Administration (FAA)

**Original dataset and download portal:** https://wildlife.faa.gov/

**Data dictionary:** https://wildlife.faa.gov/assets/fieldlist.pdf

**License:** Publicly accessible U.S. government data. A dataset-specific license has not been explicitly confirmed.

| Dataset Attribute | Value |
|---|---:|
| Original records | 362,937 |
| Original variables | 102 |
| Analytical records | 307,438 |
| Final variables | 16 |
| Record retention | 84.71% |
| Temporal coverage | 1990–2026 |
| Predictive features | 6 |

The analytical scope is restricted to wildlife strike reports associated with eligible U.S. airport locations.

The 2026 observation period is incomplete and is excluded from annual trend visualization and predictive model development.

The original `Public.xlsx` workbook is approximately 153.15 MiB and exceeds GitHub's regular file-size limit. It must be obtained separately from the official FAA database.

A newer FAA export may differ from the fixed dataset snapshot used in this project.

## 5. Data Pipeline Architecture

![WISE Data Pipeline Architecture](pipeline/data_pipeline.png)

WISE implements a file-based batch analytics pipeline consisting of data sourcing, ingestion, storage, preprocessing, analytics, and dashboard visualization.

A monthly batch refresh strategy is proposed for organizational implementation, subject to the availability of updated FAA data.

## 6. Data Preprocessing

The preprocessing pipeline includes:

- Raw data profiling and relevant variable selection.
- Geographic filtering to establish the analytical scope.
- Resolution of repeated incident identifiers.
- Missing value treatment and categorical standardization.
- Numerical outlier assessment.
- Altitude category feature engineering.
- Final data validation and Parquet export.

The final analytical dataset contains 307,438 unique incident records and 16 variables.

Missing predictor information is represented by explicit Unknown categories rather than unsupported numerical or categorical imputation.

## 7. Analytical Findings

### 7.1 Descriptive Analytics

| Key Performance Indicator | Result |
|---|---:|
| Total reported wildlife strikes | 307,438 |
| Reports with indicated damage | 17,285 |
| Reports without indicated damage | 290,153 |
| Recorded aircraft damage rate | 5.62% |

Key findings:

- The recorded aircraft damage rate decreased from 15.04% in 1990 to 3.63% in 2025.
- Large wildlife recorded the highest damage rate among known size categories at 30.17%.
- Climb recorded the highest damage rate among eligible flight phases at 14.19%.
- Approach accounted for 7,506 damaging reports, representing approximately 43.42% of the total recorded damage burden.

These findings demonstrate the importance of considering both conditional damage probability and absolute damage burden.

### 7.2 Predictive Analytics

Two classification models were developed using six categorical predictors and `INDICATED_DAMAGE` as the binary target variable.

| Data Partition | Period | Records |
|---|---|---:|
| Training | 1990–2021 | 223,963 |
| Validation | 2022–2023 | 30,666 |
| Independent testing | 2024–2025 | 37,203 |

Random Forest was selected based on its superior validation performance compared with the Logistic Regression baseline.

#### Independent Test Performance

| Metric | Logistic Regression | Random Forest |
|---|---:|---:|
| ROC-AUC | 0.8829 | **0.8907** |
| Average Precision | 0.3419 | **0.3552** |
| Brier Score | 0.0274 | **0.0270** |
| Precision | 0.3951 | **0.4084** |
| Recall | 0.4300 | **0.4346** |
| F1-score | 0.4118 | **0.4211** |

Permutation Feature Importance identified wildlife size, aircraft mass category, and altitude category as the three most influential predictors.

The model is intended for strategic risk prioritization rather than real-time safety-critical decision-making.

### 7.3 Prescriptive Analytics

Risk groups are ranked using expected damage burden, calculated as reported strike frequency multiplied by mean predicted damage probability.

#### Top Three Mitigation Priorities

| Rank | Risk Group | Predicted Damage Probability | Expected Damaging Reports |
|---|---|---:|---:|
| 1 | Large wildlife — Approach | 41.51% | 188.88 |
| 2 | Small wildlife — Approach | 2.94% | 159.96 |
| 3 | Medium wildlife — Approach | 15.57% | 150.73 |

The three priority groups account for 499.57 expected damaging reports, representing 33.17% of the total expected damage burden within the 2024–2025 reference population.

#### What-If Mitigation Simulation

| Scenario | Assumed Effectiveness | Expected Damaging Reports Avoided | Overall Expected Reduction |
|---|---:|---:|---:|
| Conservative | 10% | 49.96 | 3.32% |
| Moderate | 20% | 99.91 | 6.63% |
| Optimistic | 30% | 149.87 | 9.95% |

The simulation assumes a proportional reduction in targeted strike frequency, while conditional damage probabilities and group composition remain unchanged.

These estimates are hypothetical planning scenarios rather than empirically demonstrated mitigation effects or guaranteed future outcomes.

## 8. Business Recommendation

Airport safety managers should prioritize additional wildlife hazard mitigation resources during the **Approach phase**, with differentiated management strategies for large, small, and medium wildlife.

Large wildlife requires targeted attention due to its higher conditional damage probability, while frequently reported small and medium wildlife should also receive preventive management.

The moderate scenario is proposed as an illustrative planning reference. Under an assumed 20% reduction in targeted strike frequency, approximately 100 expected damaging reports could be avoided within a comparable historical reference population.

Existing aviation safety procedures must remain in place across all flight phases.

## 9. Technology Stack

| Component | Technology |
|---|---|
| Programming | Python |
| Development Environment | Google Colab |
| Data Processing | pandas, NumPy |
| Excel Ingestion | python-calamine |
| Data Storage | XLSX, CSV, Parquet |
| Visualization | Matplotlib, Plotly |
| Machine Learning | scikit-learn |
| Model Serialization | joblib |
| Dashboard | HTML, CSS, JavaScript |
| Version Control | GitHub |
| Deployment | GitHub Pages |

## 10. Repository Structure

The intended submission structure is:

- `README.md` — Project overview and documentation.
- `requirements.txt` — Python dependencies.
- `notebook/2802458440_analysis.ipynb` — Complete analytical workflow.
- `pipeline/data_pipeline.png` — Data pipeline architecture.
- `data/raw/` — Raw dataset location and sample data.
- `data/processed/` — Processed dataset, analytical outputs, and trained model.
- `dashboard/build_dashboard.py` — Dashboard generation script.
- `dashboard/dashboard.html` — Standalone interactive dashboard.
- `dashboard/screenshots/` — Dashboard documentation.
- `report/` — Final project report.

## 11. Reproducibility and Execution

### Step 1 — Obtain the Repository

Clone or download this repository from GitHub.

### Step 2 — Install Dependencies

From the project root, install the required Python libraries:

`pip install -r requirements.txt`

### Step 3 — Obtain the FAA Dataset

Download the original Excel dataset from the official FAA Wildlife Strike Database portal and place the workbook at:

`data/raw/Public.xlsx`

The full dataset is not distributed through GitHub due to its file size.

### Step 4 — Execute the Notebook

Open `notebook/2802458440_analysis.ipynb` using Google Colab or a compatible Jupyter environment.

The development workspace uses Google Drive. For execution in another environment, configure the project root to reference the downloaded repository.

Execute the notebook sequentially from Step 1 through Step 5.

The random seed is fixed at 42, and chronological data partitions are used for predictive modeling.

### Step 5 — Regenerate the Dashboard

Once the processed dataset and analytical outputs are available under `data/processed/`, execute the following command from the repository root:

`python dashboard/build_dashboard.py`

The generated `dashboard/dashboard.html` can be opened directly using a web browser.

## 12. Limitations

- Wildlife strike reporting may be incomplete or selective.
- Recorded damage indicators do not necessarily represent independently verified damage outcomes.
- Missing predictor information may influence model performance.
- The absence of flight exposure data prevents estimation of wildlife strike probability per flight.
- Observational associations do not establish causality.
- The predictive model exhibits aggregate probability overestimation and sensitivity to reporting completeness.
- Mitigation effectiveness and implementation costs are unavailable.
- WISE supports strategic decision-making rather than safety-critical operational decisions.

## 13. AI Tool Disclosure

OpenAI ChatGPT was used to assist with project planning, analytical methodology, Python code development, debugging, interpretation, documentation, and dashboard implementation.

The reported analytical results were generated by executing the project code using the original FAA dataset.

Detailed AI tool usage will be documented in the final report appendix.

## 14. References

Federal Aviation Administration. (n.d.). *FAA Wildlife Strike Database*. https://wildlife.faa.gov/

Federal Aviation Administration. (n.d.). *Wildlife hazard mitigation*. https://www.faa.gov/airports/airport_safety/wildlife

Federal Aviation Administration. (n.d.). *Wildlife strike database field definitions*. https://wildlife.faa.gov/assets/fieldlist.pdf

---

**WISE — Identify Risk. Predict Damage. Prioritize Mitigation.**

Developed as an academic Enterprise Analytics project at BINUS University.
