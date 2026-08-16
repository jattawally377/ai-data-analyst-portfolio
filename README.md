# AI Data Analyst Internship Programme, Uptrail

Six week programme covering the full analytics workflow: cleaning, SQL, exploratory analysis, predictive modelling, dashboards, and AI assisted workflow evaluation. Completed August 2026 with a Certificate of Excellence.

Each notebook follows the same structure: a framing section written before any code, a documented data pipeline, exploratory analysis with observation, insight and recommendation for every chart, one predictive or statistical test, and a written reflection on where AI helped and where it needed correcting.

## Projects

### Week 2, Data Quality Audit and Revenue Reconciliation
`Week_2_Project_Completed.ipynb`

Two departments reported fulfilment rates 2.5 percentage points apart, 94.2 percent against 91.7 percent. Audited 1,103 delivery records, traced the gap to inconsistent status labelling and duplicate shipment records rather than a genuine performance difference, and resolved true depot level fulfilment to between 91.0 and 93.6 percent.

Skills: data quality auditing, deduplication logic, string standardisation, reconciliation reporting.

### Week 3, SaaS Growth Metrics and Stakeholder Analysis
`Week_3_Project_Completed.ipynb`

Analysed subscription, usage and support data for a SaaS business across three executive lenses. Found Net Revenue Retention of 100 percent for Enterprise customers against 80.3 percent for Growth and 71.6 percent for Starter, both below the 85 percent healthy retention line, and that customers below 30 percent feature adoption churned at 58.7 percent against 9.0 percent for customers above that threshold, more than six times higher.

Skills: cohort analysis, retention metrics, multi stakeholder framing, correlation analysis.

### Week 4, Insurance Claims Risk Model
`Week_4_Project_Completed.ipynb`

Built and evaluated a classification model predicting high value insurance claims, AUC 0.658. Ran a full threshold analysis and a fairness check by driver age and data completeness, finding accuracy fell to 44.8 percent for young drivers and 51.5 percent for records with missing postcode data against 62.5 percent overall, and recommended against deployment until that gap was addressed.

Skills: classification, threshold and cost analysis, bias auditing, deployment judgement.

### Week 5, UK Airline Executive Analytics Capstone
`Week_5_Capstone_Airline_Analytics.ipynb`

End to end capstone merging four operational datasets, 12,380 flights across 22 routes, into a single pipeline. Found that a quarter on quarter load factor trend looked like recovery while the year on year comparison showed a widening decline, 1.7 to 4.5 points behind the prior year each quarter. Built a Random Forest classifier to flag underfilled flights ahead of departure, AUC 0.829, with bias testing across four route categories and a threshold recommendation grounded in the asymmetric cost of a missed flight against a false alarm. Delivered through a Power BI dashboard with DAX measures and functional slicers, and a one page executive summary for three stakeholders with conflicting priorities.

Skills: multi source data pipelines, feature engineering, classification, bias evaluation, Power BI, executive communication.

## Stack

Python, Pandas, NumPy, Scikit-learn, Matplotlib, Seaborn, SciPy, SQL, Power BI

## Note on AI use

Each notebook includes a written reflection on where AI tools helped and where their output needed correcting before it could be trusted, verified against the underlying data rather than accepted as given.
