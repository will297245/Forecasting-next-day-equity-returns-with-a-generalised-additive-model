# Can a GAM improve forecasts of next-day stock returns?

This investigation considers whether a generalised additive model (GAM) can improve forecasts of AAPL’s next-day log returns relative to an ordinary least squares (OLS) linear model. For both, their respective model covariates were determined by minimisation of AIC on the training dataset.

The initial linear model provides a benchmark for assessing conditional associations between returns and information available at the preceding close. Residual diagnostics then help identify potential departures from its assumptions, including nonlinear relationships that a GAM might capture.

[Download the HTML report](https://github.com/will297245/Ghosal_Daily_Price_Forecast/raw/refs/heads/main/GAM_Quarto.html) · [View the Quarto source](GAM_Quarto.qmd)
