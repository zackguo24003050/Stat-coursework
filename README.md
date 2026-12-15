# Factors associated with annual asthma attack frequency

UCL · STAT0026 Statistics for Medical Scientists · Individual coursework in R

How did annual asthma attack counts vary with smoking, recurrent respiratory infections, and body mass index (BMI) among 500 people in the coursework dataset?

## Methods

I explored the distributions of the variables, fitted multivariable linear models, and tested whether the association between lung function (FEV₁) and attack frequency varied with age. The linear models produced skewed residuals and prediction intervals extending below zero, an impossible value for an attack count.

I therefore fitted Poisson regression models with a log link. The adjusted model included smoking, recurrent respiratory infection, BMI, sex, urban residence, age, FEV₁, and an interaction between age and FEV₁.

## Results

Smokers had an estimated **43% higher annual attack count** than nonsmokers with the same values for the other modeled factors.

| Comparison | Adjusted count ratio | 95% confidence interval |
| --- | ---: | ---: |
| Smokers vs. nonsmokers | 1.43 | 1.19–1.73 |
| Recurrent respiratory infection vs. none | 1.16 | 1.01–1.34 |
| Each 1-unit increase in BMI | 1.031 | 1.014–1.048 |

The estimate for urban residence was too imprecise to interpret. These associations describe variation in asthma burden in this sample and cannot establish causality.

[Download the R code, plots, and model output](./Coursework-script.html?raw=true) and open the HTML file in a browser.
