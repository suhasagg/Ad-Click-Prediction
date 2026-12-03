# Ad Click Prediction
Given an online ad, this application uses Apache Spark's MLlib library to implement SVM, Naive Bayes, and Logistic Regression to predict whether the ad will be clicked by a user or not.

## Data

Data was taken from [Criteo Labs](http://labs.criteo.com/) and is sample of Kaggle Display Advertising Challenge Dataset.
It can be downloaded after you accept the agreement
[http://labs.criteo.com/downloads/2014-kaggle-display-advertising-challenge-dataset/](http://labs.criteo.com/downloads/2014-kaggle-display-advertising-challenge-dataset/).

It is structured as lines of observations where first is click or no click(1,0) and rest are features.

The columns are tab separeted with the following schema:
<label> <integer feature 1> ... <integer feature 13> <categorical feature 1> ... <categorical feature 26>

When a value is missing, the field is just empty.
There is no label field in the test set.

The training dataset consists of a portion of Criteo's traffic over a period
of 7 days. Each row corresponds to a display ad served by Criteo and the first
column is indicates whether this ad has been clicked or not.
The positive (clicked) and negatives (non-clicked) examples have both been
subsampled (but at different rates) in order to reduce the dataset size.

There are 13 features taking integer values (mostly count features) and 26
categorical features. The values of the categorical features have been hashed
onto 32 bits for anonymization purposes. 
The semantic of these features is undisclosed. Some features may have missing values.

The rows are chronologically ordered.

## Process

1) Sample is first parsed and loaded in context.
2) Transformed so it can be used in support vector machines, logistic regression, and naive bayes
3) Model created from the training data after making a 70-15-15 split for the training, validation, and testing set, respectively.
5) Iterations are performed on each three algorithms to generate the model with best parameters.

## Google Ads engineering — repository-specific visual design gallery

CTR model evaluation and feature lineage. Historical Spark MLlib SVM, Naive Bayes and logistic regression project uses Criteo sample data; proposed Google Ads adaptation is offline, not an auction or live bidding system. These ten diagrams describe independent conceptual proposals; they do not claim Google integration, deployment, measured results or affiliation.

### 01. Offline CTR training

![Ad-Click-Prediction: Offline CTR training](docs/graphics/google-ads/01-system-architecture.svg)

**Concept and architecture.** Retain the historical baseline classifiers; isolate train/validation/test before fitting encoders.

**How to read it.** Read the ordered stages from left to right; preserve evidence and state. Components: Licensed click dataset; Chronological split; Feature encoding; Model training; Holdout evaluation.

### 02. Feature lineage graph

![Ad-Click-Prediction: Feature lineage graph](docs/graphics/google-ads/02-knowledge-graph.svg)

**Concept and architecture.** Track source, feature transforms and evaluation splits; prevent label leakage.

**How to read it.** Nodes are domain components; arrows identify proposed dependencies or associations. Components: Model version; Feature snapshot; Training partition; Click label; Calibration model; Evaluation record.

### 03. Classifier comparison

![Ad-Click-Prediction: Classifier comparison](docs/graphics/google-ads/03-data-pipeline.svg)

**Concept and architecture.** Compare on identical held-out data; calibrate scores where required.

**How to read it.** Branches show distinct inputs or analyses that converge for a checked result. Components: Same training split; Logistic regression; Naive Bayes; SVM; Holdout comparison.

### 04. Temporal holdout protocol

![Ad-Click-Prediction: Temporal holdout protocol](docs/graphics/google-ads/04-evaluation.svg)

**Concept and architecture.** Time-ordered splits better approximate changing traffic; avoid random leakage across time.

**How to read it.** Read the ordered stages from left to right; preserve evidence and state. Components: Training days; Validation days; Calibration split; Future holdout; Drift monitoring.

### 05. CTR metric board

![Ad-Click-Prediction: CTR metric board](docs/graphics/google-ads/05-governance.svg)

**Concept and architecture.** Choose metrics for sparse clicks and probability quality; no numeric results invented.

**How to read it.** Compare separate criteria; cells are not measurements. Components: Log loss; Brier score; PR-AUC; Calibration error; Coverage; Feature drift.

### 06. Google input boundaries

![Ad-Click-Prediction: Google input boundaries](docs/graphics/google-ads/06-use-case.svg)

**Concept and architecture.** Google aggregate reporting is not impression-level auction training data.

**How to read it.** Sources are separated from mapping and analysis outputs. Components: Authorized Criteo data; Ads aggregate metrics; Approved feature tables; Separate data contracts; Offline evaluation; Review report.

### 07. Probability calibration

![Ad-Click-Prediction: Probability calibration](docs/graphics/google-ads/07-cloud-deployment.svg)

**Concept and architecture.** Never interpret uncalibrated SVM scores as direct click probabilities.

**How to read it.** Read the ordered stages from left to right; preserve evidence and state. Components: Raw model score; Held-out calibration fit; Calibrated probability; Reliability assessment; Reject unstable model.

### 08. Class imbalance handling

![Ad-Click-Prediction: Class imbalance handling](docs/graphics/google-ads/08-domain-scenario.svg)

**Concept and architecture.** Subsampling changes observed click prevalence; account for it when estimating probabilities.

**How to read it.** Compare separate criteria; cells are not measurements. Components: Sampling ratio; Class weights; Train distribution; Holdout distribution; Calibration correction; Baseline comparison.

### 09. Model decision limits

![Ad-Click-Prediction: Model decision limits](docs/graphics/google-ads/09-domain-controls.svg)

**Concept and architecture.** CTR prediction is not a bidding strategy or conversion optimization engine.

**How to read it.** Nodes are domain components; arrows identify proposed dependencies or associations. Components: Offline CTR model; Predicted score; Human model review; Feature restrictions; No live bid execution.

### 10. Regression and reproducibility

![Ad-Click-Prediction: Regression and reproducibility](docs/graphics/google-ads/10-domain-validation.svg)

**Concept and architecture.** Record versioned fixtures and metrics before considering any deployment.

**How to read it.** Read the ordered stages from left to right; preserve evidence and state. Components: Dataset checksum; Feature version; Seeded training; Temporal metric comparison; Model review.
