# Factors associated with annual asthma attack frequency

UCL · STAT0026 Statistics for Medical Scientists · Individual coursework in R

Which factors were associated with the number of asthma attacks over one year among 500 people? I examined lung function, demographics, smoking, physical activity, respiratory infection, and place of residence.

## 1. Exploratory data analysis

Participants ranged from 18 to 85 years old. The sample included 57 smokers and 443 nonsmokers, and 325 urban and 175 non-urban residents.

<p>
  <img src="figures/continuous-distributions.png" width="49%" alt="Histograms of BMI, physical activity, FEV1, and age">
  <img src="figures/categorical-distributions.png" width="49%" alt="Counts by respiratory infection, sex, smoking, and residence">
</p>

Lung function, measured by forced expiratory volume in one second (FEV₁), declined with age in this sample (Pearson’s r = −0.774). The scatterplot showed a similar pattern in both sexes.

<p>
  <img src="figures/scatter-matrix.png" width="49%" alt="Pairwise relationships among continuous variables">
  <img src="figures/fev1-age.png" width="49%" alt="FEV1 by age and sex with a fitted regression line">
</p>

Welch’s two-sample t-tests showed that urban residents were older on average than non-urban residents (49.0 vs. 36.8 years) and smokers had lower mean FEV₁ than nonsmokers (2.86 vs. 3.34). Both comparisons had p < 0.001.

<p>
  <img src="figures/age-residence.png" width="49%" alt="Age by urban residence">
  <img src="figures/fev1-smoking.png" width="49%" alt="FEV1 by smoking status">
</p>

## 2. Simple linear regression

I fitted a separate model for each of eight predictors. FEV₁ explained the most variation in annual attack counts (R² = 0.426). Each one-unit increase in FEV₁ was associated with **2.94 fewer attacks per year** on average (95% CI 2.64–3.24 fewer).

<p>
  <img src="figures/continuous-predictors.png" width="49%" alt="Attacks versus FEV1, age, BMI, and physical activity">
  <img src="figures/lung-function.png" width="49%" alt="Simple linear regression of annual attacks on FEV1">
</p>

### Model diagnostics and prediction

Most participants had zero attacks. The distribution had a long right tail, and the residual plots showed uneven variation and a departure from normality in the upper tail.

<img src="figures/attack-distribution.png" width="50%" alt="Distribution of annual asthma attack counts">

<p>
  <img src="figures/simple-residuals.png" width="49%" alt="Simple model residuals versus fitted values">
  <img src="figures/simple-qq.png" width="49%" alt="Normal Q–Q plot for the simple model">
  <img src="figures/simple-scale-location.png" width="49%" alt="Scale–location plot for the simple model">
  <img src="figures/simple-leverage.png" width="49%" alt="Residuals versus leverage for the simple model">
</p>

At all three FEV₁ quartiles, the 95% prediction interval for an individual extended below zero, an impossible value for a count.

| FEV₁ | Predicted mean attacks | 95% CI for the mean | 95% prediction interval |
| --- | ---: | ---: | ---: |
| 2.950 (lower quartile) | 2.70 | 2.52 to 2.88 | −0.74 to 6.14 |
| 3.325 (median) | 1.60 | 1.44 to 1.75 | −1.84 to 5.03 |
| 3.650 (upper quartile) | 0.64 | 0.45 to 0.83 | −2.80 to 4.08 |

## 3. Multiple linear regression

I compared models after removing predictors one at a time. Dropping physical activity slightly improved adjusted R². Of the five interactions tested, FEV₁ × age gave the largest improvement in fit.

| Model | Adjusted R² | Residual standard error |
| --- | ---: | ---: |
| All eight predictors | 0.5399 | 1.5627 |
| Seven predictors, excluding physical activity | 0.5403 | 1.5619 |
| Seven predictors plus FEV₁ × age | 0.6327 | 1.3963 |

Despite the improved fit, the residuals still formed diagonal bands and the Q–Q plot showed a heavy upper tail. I therefore examined a model for count data.

<p>
  <img src="figures/multiple-residuals.png" width="49%" alt="Residuals versus fitted values for the final multiple linear model">
  <img src="figures/multiple-qq.png" width="49%" alt="Q–Q plot for the final multiple linear model">
</p>

## 4. Poisson regression

I fitted a Poisson model with a log link, first with FEV₁ alone and then with the same predictors and interaction as the final linear model. In the unadjusted model, a one-unit increase in FEV₁ corresponded to an expected count ratio of 0.211 (95% CI 0.188–0.238).

| Adjusted comparison | Expected count ratio | 95% CI | p-value |
| --- | ---: | ---: | ---: |
| Smokers vs. nonsmokers | 1.432 | 1.186–1.728 | <0.001 |
| Recurrent respiratory infection vs. none | 1.163 | 1.012–1.337 | 0.033 |
| BMI, per one-unit increase | 1.031 | 1.014–1.048 | <0.001 |
| Male vs. female | 0.866 | 0.754–0.994 | 0.041 |

After adjustment, smokers had an estimated **43% higher annual attack count** than nonsmokers. Recurrent respiratory infection and higher BMI were also associated with more attacks. The Poisson model showed limited evidence for the FEV₁ × age interaction (p = 0.177). The urban residence estimate was too imprecise to interpret.

These associations describe the coursework sample and cannot establish causality.

[Download the original R analysis](./Coursework-script.html?raw=true) and open the HTML file in a browser to view the code, figures, and full model output.
