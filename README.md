# Used Car Price Prediction 🚗📊

This project applies data analytics techniques to predict **used car prices** based on key features such as mileage, age, brand, fuel type, and transmission. It was developed as part of a data analytics course and demonstrates skills in data preprocessing, exploratory analysis, predictive modeling, and statistical hypothesis testing.

## 📂 Project Structure

- **/notebooks**
  - `Data Analytics Group 3 - Used Cars.ipynb` → Main notebook with data exploration, visualization, and predictive modeling.
- **/data**
  - `Cars_rdm.csv` → Dataset used for analysis (100,000 car listings).
- **/presentation**
  - `Data Analytics Presentation.pdf` → Final presentation slides.

## 🚀 How to Run

### Option 1: Local Development

1. Clone this repository:

   ```bash
   git clone https://github.com/cam-bell/used-car-price-prediction.git
   cd used-car-price-prediction
   ```

2. Install dependencies:

   ```bash
   pip install -r requirements.txt
   ```

3. Open the notebook:

   ```bash
   jupyter notebook notebooks/Data\ Analytics\ Group\ 3\ -\ Used\ Cars.ipynb
   ```

### Option 2: Google Colab (Recommended for Quick Start)

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/cam-bell/used-car-price-prediction/blob/main/notebooks/Data%20Analytics%20Group%203%20-%20Used%20Cars.ipynb)

Click the Colab badge above to open the notebook directly in Google Colab. This option:

- ✅ No local setup required
- ✅ Free GPU/TPU access
- ✅ All dependencies pre-installed
- ✅ Easy sharing and collaboration

## 🔍 Key Features Analyzed

- **Price**: Target variable for prediction
- **Mileage (Km)**: Kilometers driven
- **Year**: Manufacturing year
- **Power (kW)**: Engine power in kilowatts
- **Manufacturer**: Car brand
- **Model**: Specific car model
- **Fuel Type**: Gasoline, Diesel, Electric, etc.
- **Transmission**: Automatic, Manual, Semi-automatic
- **Country**: Origin country

## 📊 Analysis Highlights

- **Data Cleaning**: Removed outliers using IQR method, handled missing values
- **Exploratory Data Analysis**: Comprehensive visualizations including histograms, boxplots, correlation heatmaps
- **Feature Engineering**: Applied both label encoding and one-hot encoding for categorical variables
- **Statistical Testing**: Performed hypothesis tests to validate feature importance
- **Machine Learning**: Implemented Random Forest regression achieving R² = 0.78
- **Anomaly Detection**: Used Isolation Forest for outlier identification

## 🛠️ Tech Stack

- **Python**: pandas, numpy, scikit-learn, matplotlib, seaborn, Jupyter
- **Machine Learning**: Random Forest, Isolation Forest, Linear Regression
- **Statistical Analysis**: Hypothesis testing, correlation analysis, ANOVA
- **Data Visualization**: Matplotlib, Seaborn, correlation heatmaps

## 👥 Team Members

- Cameron Bell
- Riccardo Valsecchi
- Israel Kollie
- Sosina Tefera

## 📈 Key Findings

- **Transmission type** significantly affects car prices (p < 0.001)
- **Fuel type** has a significant impact on pricing (p < 0.001)
- **Mileage** shows negative correlation with price (-0.529)
- **Year** and **power (kW)** show positive correlation with price
- Random Forest model explains 78% of price variance

## 🔬 Statistical Insights

- ANOVA tests confirm significant price differences across transmission types (F = 10,681.996)
- Model variations show significant price differences (F = 37.419)
- All numerical features show statistically significant correlations with price (p < 0.001)

## 📝 Usage Notes

- The notebook includes comprehensive data preprocessing steps
- Both encoding approaches (label vs. one-hot) are implemented and compared
- Hyperparameter tuning is demonstrated on a sample dataset for performance
- All visualizations are automatically generated and saved
