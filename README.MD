# Ad Click Prediction and CTR Optimization Using Logistic Regression

## Project Overview

This project develops a machine learning model to predict the probability of users clicking on online advertisements. The objective is to identify factors associated with advertisement engagement and develop a data-driven framework for optimizing Click-Through Rates (CTR).

The project combines exploratory data analysis, statistical hypothesis testing, predictive modelling and business recommendations.

## Business Objectives

- Predict advertisement click probabilities using Logistic Regression.
- Identify key factors associated with advertisement engagement.
- Develop a probability-based advertisement delivery framework.
- Support data-driven targeting decisions and improved advertising efficiency.

## Dataset Overview

The dataset consists of 10,000 advertisement impressions and 13 variables covering user demographics, website engagement, advertisement characteristics and historical click behaviour.

| Attribute | Details |
|---|---|
| Total records | 10,000 |
| Original features including target | 13 |
| Target variable | Clicked |
| Problem type | Binary Classification |
| Overall CTR | 71.18% |
| Train-test split | 80:20 |

## Tools and Technologies

- Python
- Pandas and NumPy
- Matplotlib and Seaborn
- SciPy
- Scikit-learn
- Jupyter Notebook

## Project Methodology

1. **Data Quality Assessment:** Missing value analysis, duplicate detection and invalid-value checks.
2. **Exploratory Data Analysis:** Advertisement placement, device performance, demographic characteristics and engagement patterns.
3. **Statistical Analysis:** Chi-square tests and Welch's independent t-test.
4. **Data Preprocessing:** Feature selection, stratified sampling, missing value imputation, one-hot encoding and numerical standardization.
5. **Predictive Modelling:** Logistic Regression and comparative benchmark evaluation.
6. **Model Interpretation:** Coefficient analysis and investigation of model dependency on device information.
7. **CTR Optimization:** Probability-based advertisement ranking and historical performance simulation.

## Key Analytical Findings

- Top Banner advertisements recorded a CTR of 72.74%, compared to 68.29% for Side Panel advertisements.
- Mobile devices recorded an unusual CTR of 100%, compared to Desktop (29.17%) and Tablet (31.31%).
- Excluding mobile impressions reduced overall observed CTR from 71.18% to 29.69%.
- Clicking users spent an average of 31.04 minutes on the website, compared to 28.15 minutes for non-clicking users.
- Advertisement Position and Device Type demonstrated statistically significant associations with clicks in exploratory hypothesis tests.

## Model Performance

| Model | Accuracy | ROC-AUC |
|---|---:|---:|
| Majority Class Baseline | 71.20% | 0.5000 |
| Device-Based Rule | 87.40% | 0.9115 |
| Logistic Regression | **87.45%** | **0.9318** |
| Logistic Regression Without Device Type | 71.20% | 0.5379 |

Logistic Regression achieved the highest accuracy and ROC-AUC among the evaluated approaches.

However, removing Device Type substantially reduced predictive performance, revealing strong model dependency on the unusual mobile click pattern. This highlights the importance of data reliability and model generalizability beyond conventional performance metrics.

## Advertisement Delivery Optimization

Predicted click probabilities were used to rank historical advertisement opportunities and evaluate a potential targeting strategy.

| Metric | Historical Test Data | Top 20% Ranked Impressions |
|---|---:|---:|
| Impressions | 2,000 | 400 |
| Actual Clicks | 1,424 | 400 |
| Observed CTR | 71.20% | 100% |

The selected impressions recorded a CTR difference of 28.80 percentage points relative to the overall test dataset.

This result demonstrates a probability-based ranking framework rather than confirmed business improvement. The outcome is influenced by the unusual mobile click pattern and does not establish incremental benefit over device-based selection.

## Business Recommendations

- Investigate the unusual mobile click pattern before deploying the predictive model.
- Conduct controlled A/B testing to evaluate advertisement placement effectiveness.
- Incorporate pre-impression website engagement into targeting decisions.
- Use validated click probabilities to prioritize eligible advertisement opportunities.
- Combine CTR with conversion rates, advertising costs and revenue metrics to support profitability optimization.

## Project Limitations

- Unusual mobile click behaviour limits model generalizability.
- Predictive performance is heavily dependent on device information.
- Repeated evaluation on the same test dataset limits independent performance assessment.
- Observed statistical associations do not establish causation.
- Advertising cost, conversion and revenue data are unavailable.
- Real-world CTR improvement requires independent validation and controlled experimentation.

## Conclusion

This project developed an interpretable Logistic Regression model for advertisement click prediction, achieving 87.45% accuracy and a ROC-AUC score of 0.9318.

Beyond predictive modelling, the analysis identified data quality concerns, investigated model reliability and developed a probability-based framework for advertisement delivery optimization.

The findings provide a foundation for data-driven advertising decisions while emphasizing the importance of reliable data, independent validation and business experimentation before deployment.

## How to Run the Project

1. Clone or download this repository.
2. Install the required Python libraries:

   `pip install pandas numpy matplotlib seaborn scipy scikit-learn jupyter`

3. Place the dataset in the project directory.
4. Open the Jupyter Notebook.
5. Run all cells sequentially.

## Skills Demonstrated

Python | Exploratory Data Analysis | Data Cleaning | Statistical Hypothesis Testing | Feature Engineering | Logistic Regression | Model Evaluation | Model Interpretability | Business Analytics
