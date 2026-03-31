# Does-Income-Affect-Democracy-Country-Panel-Analysis
Panel data analysis of 195 countries (1960–2000) examining the relationship between GDP per capita and democracy. The study applies OLS and fixed effects models with clustered standard errors to estimate how income relates to democracy while accounting for country-specific and time effects.

DATA:

Cross-country panel dataset covering approximately 195 countries from 1960–2000. Observations are recorded at 5-year intervals (1960, 1965, …, 2000), resulting in a repeated cross-section panel structure rather than annual time series data.

Key variables:
Democracy index (Dem_ind)
Log GDP per capita (Log GDPPC)
Country and year identifiers

The dataset is unbalanced, with missing observations across countries and time periods.

DATA PREPARATION:

The dataset was structured for panel econometric analysis. Variables were cleaned, validated for consistency, and formatted for regression estimation. The final structure supports variation across both countries and the time required for fixed effects modelling.

METHODOLOGY:

Three models were estimated:

OLS regression: baseline relationship between income and democracy
Country fixed effects: controls for time-invariant differences across countries
Two-way fixed effects: controls for both country and global time effects

Standard errors were clustered at the country level to account for correlation over time within countries.

KEY RESULTS:
Baseline OLS shows a positive and statistically significant relationship between income and democracy (β ≈ 0.24).
After adding country fixed effects, the coefficient decreases significantly (β ≈ 0.08).
With two-way fixed effects, the relationship weakens further and becomes statistically weak or insignificant (β ≈ 0.03–0.05, depending on specification).
Results suggest the raw relationship is largely driven by unobserved country and time-specific factors.

INTERPRETATION:

The positive relationship between GDP per capita and democracy observed in the pooled OLS model weakens substantially once country and time fixed effects are included. This indicates that the initial correlation is largely driven by persistent cross-country differences and global time trends rather than a strong independent effect of income.

After controlling for unobserved heterogeneity, the estimated effect of income becomes smaller and, in some specifications, statistically insignificant, suggesting limited evidence of a robust causal relationship between income and democracy in this dataset.

However, the analysis is subject to several limitations. It is based on observational panel data, which limits causal interpretation. Omitted variables such as institutional quality, culture, or geography may still bias estimates. The democracy index is a simplified measure and may not fully capture institutional complexity. Additionally, the dataset is unbalanced and observed at 5-year intervals, which reduces temporal resolution and may affect sensitivity to short-term changes. Results may also vary depending on model specification.


