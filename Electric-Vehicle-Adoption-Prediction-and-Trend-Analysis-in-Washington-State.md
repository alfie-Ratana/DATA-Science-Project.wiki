Project Title: **Electric Vehicle Adoption Prediction and Trend Analysis in Washington State**

**Team 8**: Kanharatana Huot (Khuot@angelo.edu) and Anaomy Somoll (Asomoll@angelo.edu)

**Project Repo:** DATA-Science-Project

**Project description:**
The goal of this project is to analyze and predict electric vehicle (EV) adoption trends across Washington State using publicly available datasets from Data.gov. As electric vehicles become more widely used, understanding their growth patterns can help identify which counties are experiencing increasing EV adoption and which areas may experience higher demand in the future.

Our team will examine historical EV registrations, vehicle characteristics, and registration activity to identify patterns and predict future trends. Using machine learning techniques such as regression, classification, and clustering, we aim to forecast EV registration counts, categorize counties by adoption growth, and group areas with similar characteristics. The results may provide useful insights for transportation planners, policymakers, and researchers interested in the future of electric vehicle adoption.

**Datasets:**

### Dataset 1: Electric Vehicle Population Size History by County

**Dataset Link:** https://catalog.data.gov/dataset/electric-vehicle-population-size-history-by-county

**Provider:** Washington State Department of Licensing (DOL)

**Purpose:** This dataset provides historical monthly vehicle registration counts across Washington State counties. We will use it to analyze EV adoption trends and predict future registrations.

**Size:** Approximately 34,000+ rows and 10 columns in a previously published version. The current size needs to be verified.

**Features and Data Types:**
- Date: Date/time — Registration reporting period.
- County: Categorical (nominal) — County name.
- Vehicle Primary Use: Categorical (nominal) — Passenger or truck classification.
- EV registration counts: Numeric (integer) — Number of registered electric vehicles.
- Total vehicle counts: Numeric (integer) — Number of registered vehicles.

**Potential Challenges:** Differences in registration counts between counties, missing values, and preparing historical data for prediction.

### Dataset 2: Electric Vehicle Population Data

**Dataset Link:** https://catalog.data.gov/dataset/electric-vehicle-population-data

**Provider:** Washington State Department of Licensing (DOL)

**Purpose:** This dataset provides information about electric vehicles currently registered in Washington State. It will help us analyze vehicle characteristics and distinguish between battery electric and plug-in hybrid vehicles.

**Size:** Approximately 300,000 rows and 16 columns (subject to verification).

**Features and Data Types:**
- County and City: Categorical (nominal)
- Make and Model: Categorical (nominal)
- Model Year: Numeric (integer)
- Electric Vehicle Type: Categorical (BEV/PHEV)
- Electric Range: Numeric
- CAFV Eligibility: Categorical

**Potential Challenges:** Missing values, unknown electric ranges, and encoding categorical variables for machine learning.

### Dataset 3: Electric Vehicle Title and Registration Activity

**Dataset Link:** https://catalog.data.gov/dataset/electric-vehicle-title-and-registration-activity

**Provider:** Washington State Department of Licensing (DOL)

**Purpose:** This dataset provides historical vehicle title and registration transactions. We will use it to study changes in EV-related activity over time and forecast future transaction volume.

**Size:** Approximately 1.89 million rows and 33 columns (subject to verification).

**Features and Data Types:**
- Transaction Date: Date/time
- Transaction Type: Categorical (nominal)
- Make and Model: Categorical (nominal)
- Model Year: Numeric (integer)
- Electric Vehicle Type: Categorical
- New or Used Vehicle: Categorical (binary)
- Sale Price: Numeric
- Odometer Reading: Numeric

**Potential Challenges:** Large dataset size, missing values, and multiple transactions involving the same vehicle.

### Project Details and Learning Tasks

Our team plans to use three electric vehicle datasets from Data.gov to analyze and predict EV adoption trends across Washington State. We will clean and prepare the data using Python and pandas, then apply machine learning algorithms to identify patterns and make predictions. Our primary objective is to forecast EV registrations across counties, while also exploring vehicle characteristics and historical registration activity.

### Planned Learning Tasks

1. **Regression — Predict Future EV Registrations:** Use historical monthly registration data to predict future EV registration counts in Washington counties using linear regression or random forest regression.

2. **Classification — Predict EV Adoption Growth:** Categorize counties into low, medium, and high EV growth groups and train classification models to predict their future growth categories.

3. **Clustering — Group Similar Counties:** Apply K-means clustering to group counties based on similarities in EV registration counts, growth rates, and adoption patterns.

4. **Classification — Predict Electric Vehicle Type:** Use vehicle characteristics, such as model year and electric range, to predict whether a vehicle is a Battery Electric Vehicle (BEV) or Plug-in Hybrid Electric Vehicle (PHEV).

5. **Regression — Forecast EV Registration Activity:** Analyze historical title and registration transactions to predict future monthly EV registration transaction volumes.

### Planned Workflow

1. Download and examine the three datasets.
2. Identify important features and data types.
3. Clean missing, duplicate, and inconsistent values.
4. Prepare data for machine learning through filtering, encoding, and aggregation.
5. Perform exploratory data analysis and create visualizations.
6. Train regression, classification, and clustering models.
7. Evaluate predictions using appropriate metrics such as MAE, RMSE, accuracy, F1-score, and silhouette score.
8. Compare results and summarize findings about EV adoption across Washington State.

### References: Related Research (Google Scholar)

Voinea, G.-D., Gîrbacia, F., Duguleană, M., & Postelnicu, C.-C. (2025). Planning future EV charging infrastructure by forecasting spatio-temporal adoption trends across heterogeneous user segments. Information, 16(11), 933.[ https://doi.org/10.3390/info16110933](https://doi.org/10.3390/info16110933)

Li, S., Tong, L., Xing, J., & Zhou, Y. (2017). The market for electric vehicles: Indirect network effects and policy design. Journal of the Association of Environmental and Resource Economists, 4(1), 89–133.[ https://doi.org/10.1086/689702](https://doi.org/10.1086/689702)

Zhou, Y. (2018). Technology adoption and critical mass: The case of the U.S. electric vehicle market. The Journal of Industrial Economics, 66(2), 423–480.[ https://doi.org/10.1111/joie.12176](https://doi.org/10.1111/joie.12176)