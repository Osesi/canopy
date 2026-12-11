FOREST FIRES PREVENTION AND WILDFIRE RISK MODELING LAB
======================================================

An end-to-end statistical and machine learning analysis investigating meteorological, spatial, and temporal drivers of wildfire occurrence and burned area using the Forest Fires dataset (forestfires.csv). The workflow progresses from Exploratory Data Analysis (EDA) and regularized regression to binary classification to support proactive wildfire prevention and resource dispatch.


PROJECT STRUCTURE
-----------------
- Forest_Fires_Prevention_Summative_Lab.ipynb : Main Jupyter Notebook containing data cleaning, EDA, regression models, regularization, classification, and operational recommendations.
- forestfires.csv                             : Input dataset containing spatial coordinates, calendar timing, Fire Weather Index (FWI) metrics, weather observations, and burned area.
- README.txt                                  : Project documentation, methodology summary, key findings, and execution instructions.


DATASET OVERVIEW (forestfires.csv)
----------------------------------
The dataset captures fire observations across spatial, temporal, fuel moisture, and meteorological dimensions:

- Spatial Coordinates : X and Y grid locations within the park boundary.
- Temporal Features   : Month of the year (month) and day of the week (day).
- Fuel Moisture & FWI : Fine Fuel Moisture Code (FFMC), Duff Moisture Code (DMC), Drought Code (DC), and Initial Spread Index (ISI).
- Weather Variables   : Temperature in degrees Celsius (temp), relative humidity percentage (RH), wind speed in km/h (wind), and rainfall in mm/m2 (rain).
- Target Variable     : Burned forest area in hectares (area), transformed via log(area + 1) for continuous regression and binarized (area > 0) for fire spread risk classification.


ANALYTICAL METHODOLOGY
----------------------
1. Data Cleaning and Preprocessing
   - Verified data integrity, feature distributions, and missing values across all records.
   - Applied a logarithmic transformation, log(area + 1), to correct severe right-skewness in burned area and evaluated outlier influence.
   - Encoded categorical calendar features (month and day) and standardized continuous predictors for regularized modeling.

2. Exploratory Data Analysis (EDA)
   - Analyzed seasonal and monthly incident distributions, identifying peak wildfire frequency and burn severity windows.
   - Examined bivariate correlations and joint distributions linking temperature, relative humidity, wind speed, and drought codes to burned area.

3. Continuous Regression Modeling (Burned Area Estimation)
   - Baseline Ordinary Least Squares (OLS): Fitted linear regression models on raw and log-transformed burned area targets.
   - Non-Linear / Quadratic OLS: Added polynomial terms to capture accelerating fire severity under combined high-temperature and dry-fuel conditions.
   - Regularized Regression (Ridge and Lasso): Applied L2 (Ridge) and L1 (Lasso) penalties to manage multicollinearity among Fire Weather Index components and improve out-of-sample generalization.

4. Binary Classification Modeling (Fire Spread Risk)
   - Reformulated the prediction problem into binary logistic classification to distinguish non-spreading ignitions (area = 0) from measurable fire spread events (area > 0).
   - Evaluated model performance across accuracy, precision, recall, and probability decision thresholds to align predictions with operational risk tolerance.


KEY FINDINGS AND RECOMMENDATIONS
--------------------------------
- Primary Environmental Drivers: Late-summer months (August and September), high ambient temperatures, and prolonged drought conditions (elevated DMC and DC values) significantly increase wildfire severity, with quadratic terms confirming non-linear risk escalation during extreme heat.
- Regression vs. Classification Trade-Offs: Extreme skewness and unpredictable suppression dynamics limit point-estimate precision in continuous burned-area regression. Binary classification provides substantially more reliable operational signals for early warning.
- Classification Performance: The logistic classification model achieved 59.22% accuracy and 77.78% recall, effectively capturing the majority of active spread events.
- Operational Dispatch Pipeline:
  1. Adopt a two-stage early-warning workflow using a calibrated probability threshold (P >= 0.45) to prioritize high recall and minimize missed fire outbreaks.
  2. Pre-position suppression crews, aerial surveillance, and rapid-response equipment during late-summer high-temperature and low-humidity windows.
  3. Integrate real-time weather station telemetry into daily risk scoring to update dispatch readiness dynamically.


REQUIREMENTS AND SETUP
----------------------
- Python 3.9 or higher
- Required Python libraries:
  - pandas
  - numpy
  - matplotlib
  - seaborn
  - scikit-learn
  - statsmodels
  - jupyter


HOW TO RUN THE NOTEBOOK
-----------------------
1. Install the required packages:
   pip install pandas numpy matplotlib seaborn scikit-learn statsmodels jupyter

2. Confirm that forestfires.csv is saved in the same directory as Forest_Fires_Prevention_Summative_Lab.ipynb.

3. Launch Jupyter Notebook:
   jupyter notebook Forest_Fires_Prevention_Summative_Lab.ipynb

4. Run all cells sequentially via Kernel -> Restart & Run All to reproduce all diagnostics, model metrics, and visualizations.