<H1 align = "center"> Diabetes Machine Learning Project </H1>
# 1 Overview
This project trains a linear regression model with clinical features such as BMI, blood pressure, and glucose levels. It will predict  disease progression one year following the baseline. The target variable is a continuous score where the higher the number, the more severe the progression. The numbers in this dataset range from 25 to 346. Identifying high-risk patients early provides medical professionals an opportunity to intervene and slow down disease progression. 

# 2 Dataset

This dataset is built into the scikit-learn Python library (Efron et al., 2004). It consists of 442 patients with 10 features. The target shows a measure of disease progression at one year follow-up. The target data ranges from 25 to 346. The features are listed in the table below. The features are standardized and further scaled down by sqrt(N) as shown in the equation below.

$$ \frac{X-\bar{x}}{\sigma \cdot \sqrt{N}} $$

| Feature | Description |
| --- | --- |
| age | Patient age |
| sex | Biological sex |
| bmi | Body Mass Index |
| bp | Average Blood Pressure |
| s1 | Total serum cholesterol |
| s2 | LDL cholesterol (bad cholesterol) |
| s3 | HDL cholesterol (good cholesterol) |
| s4 | Total cholesterol / HDL ratio |
| s5 | Log of serum triglycerides |
| s6 | Blood glucose level |
# 9. Technologies Used
* Python
* scikit-learn
* pandas
* matplotlib
* numpy

Efron, B., Hastie, T., Johnstone, I., & Tibshirani, R. (2004). 
Least Angle Regression. Annals of Statistics.