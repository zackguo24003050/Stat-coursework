# Factors associated with annual asthma attack frequency

UCL · STAT0026 Statistics for Medical Scientists · Individual coursework in R

Among 500 people in the coursework dataset, smokers had an estimated **43% higher annual asthma attack count** than nonsmokers after adjustment. Recurrent respiratory infection and higher body mass index (BMI) were also associated with more attacks.

![Adjusted count ratios and 95% confidence intervals for smoking (1.432, 1.186–1.728), recurrent respiratory infection (1.163, 1.012–1.337), and each additional BMI unit (1.031, 1.014–1.048).](figures/adjusted-counts.png)

## Why use a count model?

Most participants had zero recorded attacks, while a few had as many as 15. Higher lung function (FEV₁) was associated with fewer attacks in the unadjusted analysis, but the fitted line predicted negative counts at high FEV₁ values.

<p>
  <img src="figures/attack-distribution.png" width="49%" alt="Right-skewed annual attack counts, with most observations at zero.">
  <img src="figures/lung-function.png" width="49%" alt="Annual attacks versus FEV₁. The unadjusted linear fit drops below zero at high FEV₁.">
</p>

I compared linear and Poisson regression models in R. The adjusted Poisson model included smoking, recurrent respiratory infection, BMI, sex, urban residence, age, FEV₁, and an age-by-FEV₁ interaction. The estimate for urban residence was too imprecise to interpret. The associations describe this sample and cannot establish causality.

[Download the R code, plots, and model output](./Coursework-script.html?raw=true) and open the HTML file in a browser.
