# Final Report: Predicting Olympic Success from National Economic Conditions

**Team:** Ahmad Mashhood, Ethan Westfall  
**Course:** IST 707  
**Repository:** https://github.com/ahmadmashhood01/IST.707-PROJECT  
**Notebooks:** `notebooks/olympic_economics_split_models.ipynb` (midterm EDA and 2016 holdout models); `notebooks/olympic_economics_final_report.ipynb` (multi-year temporal experiments, model families, groups, and tuned predictions)  
**Supporting outputs:** `notebooks/final_tuned_metrics.csv`, `notebooks/best_model_predictions_total_medals.csv`  
**Slides:** `final_slides.pdf` (presentation deck; prepared separately)

---

## Problem

Countries compete at the Olympics every year; however, the resources they are given to compete vary. Economic factors such as GDP, population, healthcare, employment and life expectancy can all greatly influence the number of athletes per country and how many they win. Our project asks how national economic indicators from the World Bank can help explain Olympic outcomes and forecast upcoming results. Our study also minimizes how much population and GDP factor in, since other studies have already proven these are two of the biggest factors for proving Olympic success

We study three regression targets: **athletes sent**, **total medals**, and **medals per athlete**. Stakeholders care about delegation planning (how many athletes to send) and about efficiency (medals relative to team size), not only raw medal totals.

---

## Stakeholders and Significance

Several groups could benefit from the results of our project.

**National Olympic Committees (NOCs)** will be able to set medal expectations to plan budgets and request government funding. Similarly, **Sports ministries** can use our findings to help countries highlight if different economic factors are affecting Olympic performance and should be focused on for improvement. Measures such as medals per athlete or medals relative to GDP and population could be useful for these comparisons.

**The International Olympic Committee (IOC) and Olympic Solidarity** may be able to provide financial support to countries that may be lacking resources that wealthier nations have. Our analysis could help identify countries that are performing below expectations and may benefit from additional support and more economic research and investment.[^5]

**Sports researchers, media, and analysts** typically compare countries using total medal counts. However, they do not often account for differences in population, wealth, or other resources. Comparing actual medal totals to predicted totals could provide a better alternative to evaluate Olympic performance and expand research.

**Athletes and coaches in developing countries** could also use these findings when seeking funding, grants, or additional support from their national Olympic committees where necessary.

GDP and population have already been studied extensively as predictors of Olympic success. Our project expands on this by working in a wider range of World Development Indicators (WDI) and by comparing models including population and GDP directly with models fit **within** population-and-wealth tiers.

---

## Related Work

Previous research shows that GDP and population are among the most important factors associated with Olympic medal counts.

Bernard and Busse examined how economic resources relate to Olympic performance, focusing on GDP and population. Their research also used statistical methods to account for countries that do not win any medals.[^1]

Johnson and Ali looked at Olympic participation and success from two perspectives: whether a country wins a medal at all and how many medals it wins. This is similar to our midterm approach of using both classification and regression models.[^2]

Vagenas and Vlachokyriakou expanded on earlier research by looking at additional factors, including team size, healthcare spending, and unemployment. Their work suggests that Olympic success is influenced by more than just the overall size of a country's economy.[^3]

More recent studies have started using machine learning and deep learning models to predict medal counts. These models often combine GDP, population, athlete participation, and previous Olympic results.[^4]

Our project builds on this research by combining historical Olympic data with World Bank indicators, comparing multiple model families across **many Olympic years**, and testing whether **tier-specific** models add value after population and GDP are included.

---

## Dataset

We combined historical Olympic results with economic data from the World Bank. Data is **not** submitted within the report; they exist in the project repository and raw sources linked below.

| Item                   | Detail                                                                                                                            |
| ---------------------- | --------------------------------------------------------------------------------------------------------------------------------- |
| Olympic outcomes       | Cleaned medal and participation records (`Dataset/olympics_data.csv`).[^olymp]                                                    |
| Economic data          | World Development Indicators (`Dataset/WDI_raw_data.csv`).[^wdi]                                                                  |
| **Final merged panel** | `Dataset/finalEcoOlydata.csv` — WDI and Olympic fields combined for modeling (13,585 rows; engineered features and targets).      |
| Midterm merged file    | `Dataset/olympic_economics.csv` (same scale; used in the split-models notebook).                                                  |
| Features               | Dozens of numeric WDI indicators after cleaning; population and GDP (and related scale variables) used explicitly in full models. |
| Reliability            | WDI is widely used for cross-country research; Olympic rows can be checked against published records.                             |

**Revisions since midpoint analysis and original study.** We moved from a single **2016 holdout** to **temporal validation**: train on earlier Olympic years, test on the next year, and expand the training window one year at a time (18 held-out Games in the final pipeline). We rebuilt **16 tiers** from population groups (-1M, 1M / 15M / 50M) and GDP-per-person groups (-$2.5,($2.5K / $15K / $30K), matching the midterm grouping idea but now applied at each Games year.

Missing economic data remains a major issue. For each training window we keep indicators with at least **80% coverage** among training delegations, impute remaining gaps with training medians, and standardize predictors for linear models. All fits include **Games-type** indicators (Summer, Winter, and combined-calendar years through 1992).

---

## Exploratory Data Analysis

Before building our models, we explored the dataset to understand the relationships between economic conditions and Olympic performance. We also looked for missing data, unusual distributions, and potential problems that could affect our models.

We focused on five main analyses.

### 1. Missing Economic Data

We first calculated the percentage of missing values for each economic indicator.

Some indicators were missing data for a large number of countries, which could make them less useful for prediction. This was especially important because countries with fewer economic resources may also have less complete reporting.

After our initial cleaning, we decided to use indicators with at least 80% coverage among the countries in our 2016 modeling dataset.

### 2. GDP and Population Distributions

We examined the distributions of GDP and population to see how much they varied between countries.

Both variables were heavily skewed, with a small number of countries having much larger economies or populations than the rest. We used logarithmic scales to make these differences easier to visualize.

These distributions also showed why feature scaling is useful when working with models such as Ridge regression.

### 3. Team Size vs. Total Medals

We compared the number of athletes each country sent to the Olympics with the number of medals it won.

We found a strong positive correlation, with a Pearson correlation coefficient of approximately **0.89** for recent Olympic Games.

This result makes sense because countries that send more athletes generally have more opportunities to win medals. However, it also suggests that some of the relationship between economic conditions and medal counts may be explained by wealthier countries being able to send larger teams.

### 4. Economic Indicators and Medal Counts Over Time

We looked at correlations between selected economic indicators and medal counts from 1990 to 2016.

Several indicators showed relationships with medal totals that were consistent with previous research on wealth and economic development. However, these relationships were not always consistent from one Olympic year to another.

In our 2016 analysis, **GDP had the strongest positive correlation with total medals (r = 0.864)** among the selected indicators. International tourism arrivals also showed a relatively strong correlation (r = 0.707), while total population had a weaker correlation (r = 0.394).

Other indicators, including private-sector credit, healthcare spending, internet usage, and life expectancy, also showed positive relationships with medal counts. Fertility rate showed a negative correlation.

These results suggest that economic conditions are important, but they do not fully explain Olympic success. It is also important to recognize that correlation does not necessarily mean one factor directly causes another.

### 5. Olympic Performance Relative to Resources

We also examined Olympic performance from a stakeholder perspective using data from the 2016 Rio Olympics.

Instead of only comparing total medal counts, we looked at measures such as medals per athlete and compared performance across economic groups.

This allowed us to identify countries that performed relatively well or poorly compared to their team sizes and economic conditions.

We believe these types of comparisons could be useful for understanding how effectively countries use their available resources.

### 6. Final EDA (Post-midterm Analysis)

The midterm notebook (Sections 1–10) documents five analyses: missing-data patterns, GDP and population distributions, team size versus medals (Pearson **r ≈ 0.89** on recent Games), indicator–medal correlations over time (2016: GDP vs. total medals **r = 0.864**), and resource-relative performance views for 2016.

The temporal notebook repeats coverage checks on the merged panel, and plots mean outcomes by Games type over time. Those plots show **delegation size** rose steadily for Summer Games while mean medals per athlete stayed relatively flat—consistent with economics explaining **who sends athletes** more than **medal efficiency**.

We did not re-print every midterm figure here; our executed notebooks remain the true source of truth for plots and tables.

---

## Null and Random Baselines

### Midterm (2016 holdout)

For regression on **total medals** (51 test countries):

| Baseline | R² | MAE | RMSE |
| --- | ---: | ---: | ---: |
| Predict training-set mean | -0.004 | 6.78 | 12.21 |
| Random uniform prediction | -29.31 | 58.62 | 67.07 |

For classification (any medal), always predicting “no medal” gave **accuracy 0.608** and **F1 0.000**.

### Final temporal protocol (multi-year)

On **total medals**, pooled across 18 held-out years (2,393 delegation-years in the export), simple baselines averaged:

| Baseline | Mean MAE | Mean RMSE |
| --- | ---: | ---: |
| Training **median** (Games-aware in full notebook) | **4.02** | 11.46 |
| Training **mean** | 6.04 | 10.77 |
| **Previous-Games** total for same country (lag) | 5.21 | 12.61 |

The lag baseline is strong in many years (countries repeat similar medal totals) but weak when the previous Games is a different season or missing. Under MAE, a low constant prediction is difficult to beat for countries that often win zero medals—an important limit on how we interpret “beats the baseline.”

---

## Best Model Performance (summary)

### Midterm snapshot (2016 only)

Ridge regression on **33 indicators** (including population and GDP) remained our best **single-year** regression model: **R² 0.673**, **MAE 3.71**, **RMSE 6.97**. Logistic regression for **any medal** reached **accuracy 0.902** and **F1 0.872**. Details and confusion matrices are in `olympic_economics_split_models.ipynb` (Sections 19–20).

### Final temporal pipeline (multi-year)

Using the same targets and tier definitions, `olympic_economics_temporal_ridge.ipynb` compares **Ridge, Lasso, decision tree, random forest, and gradient boosting** under a shared temporal split. Feature blocks include **size and wealth** (population, GDP, GDP per person, GNI per person when covered), **other WDI**, and **all WDI** together, plus Games-type dummies. **Within-tier** models fit **other WDI** separately for each of the 16 tiers when sample rules are met (≥25 training rows across ≥3 Olympic years).

**Headline findings from the executed comparison (Section 14):**

- **Athletes sent:** **Random forest** (pooled all-WDI, fixed hyperparameters in Part 4) had the **lowest mean MAE** among the five families and beat the pooled training median in **15 of 18** test years.
- **Total medals and medals per athlete:** The **historical median** baseline still achieved **lower mean MAE** than the pooled all-WDI models for these targets; medal counts are sparse and heavy-tailed, so flexible models struggle to beat a low constant prediction under MAE.
- **Other WDI vs. size/wealth only:** For Ridge, adding other indicators reduced MAE in most years for athletes sent and medals per athlete, and in many years for total medals—evidence that indicators beyond population and GDP carry signal, even when absolute error remains high.
- **Within-tier fits:** Separate tier models often beat pooled other-WDI on the same held-out delegations, but tier medians remained competitive—especially for medals.

**Tuned models and predictions.** We added inner validation (last training Olympic year) and **grid search** for **Ridge** (α on a log grid from 1 to 1000) and **random forest** (`n_estimators`, `max_depth`, `min_samples_leaf`) on the **pooled all-WDI** block for **total medals**. Mean outer-fold results:

| Model | Mean MAE | Mean RMSE | Folds |
| --- | ---: | ---: | ---: |
| Tuned **random forest** | **4.38** | **8.80** | 18 |
| Tuned **Ridge** | 5.68 | 10.49 | 18 |
| Training median baseline | 4.02 | 11.46 | 18 |

Predictions are exported to `notebooks/best_model_predictions_total_medals.csv` (year, country, tier, actual and predicted totals, and which tuned model won on MAE for that year). For stakeholder-facing **delegation** forecasts, the Part 4 comparison still favors **tuned random forest** on athletes sent; for **raw medal totals**, errors remain large and the median baseline is a tough floor.

**Metrics note:** Regression R² averaged across diverse held-out years can be negative when a year’s medal distribution is hard to explain; we prioritize **MAE** and **year-by-year** comparisons, consistent with the notebook.

---

## Problems and Challenges

- **Missing and uneven WDI coverage** — Still addressed with coverage thresholds and median imputation; tiers with small training samples remain noisy.
- **Temporal leakage vs. realism** — We use WDI values from the Games year (as in the notebook), which measures **historical fit**, not a strict pre-Games forecast. Future work should freeze inputs to a publication date before the opening ceremony.
- **Heavy tails and zeros** — Many delegations win zero medals; MAE rewards conservative low predictions.
- **Correlated indicators** — Ridge/Lasso and tree ensembles share importance across correlated development variables.
- **Midterm vs. final evaluation** — 2016 random-split metrics are not directly comparable to temporal folds; we report both where they answer different questions.

---

## Experiments

We organized work into **documented runs** rather than ad hoc tweaks. The random/null baselines above do **not** count toward the three required families.

### Evaluation protocol (final)

1. Eligible delegations: matched WDI code, positive athletes sent, non-negative medal total.
2. **Outer loop:** first three Olympic years train; each later year is held out once; training window grows.
3. **Features:** indicators with ≥80% training coverage; size/wealth block always considered for “all WDI” models; Games-type dummies included.
4. **Tier runs:** other-WDI models per tier vs. pooled other-WDI and tier medians.
5. **Metrics:** MAE, RMSE, and R² computed on the same held-out delegations for every model compared in a table.

### Model families and tuning

| Family | Role | Tuning (final) |
| --- | --- | --- |
| **Ridge** | Linear baseline with shrinkage on standardized WDI | Fixed α=100 in the family comparison; then **grid search** on α (1–1000) with an inner-year holdout for the tuned runs |
| **Lasso** | Sparse linear alternative | Fixed α=0.02 in the family comparison; tracks nonzero coefficients across folds |
| **Decision tree** | Nonlinear splits, interpretable | Fixed depth settings in the shared temporal helper |
| **Random forest** | Ensemble splits; best on delegation size | Fixed settings in the family comparison; then **grid search** on tree count, depth, and leaf size |
| **Gradient boosting** | Boosted trees | Fixed settings in the shared temporal helper |

**Feature variants:** size-and-wealth only, other WDI only, all WDI pooled, all WDI within tier, plus median baselines—compared across **three targets** and **18 test years**.

**2016 midterm runs (split notebook):** Ridge full vs. reduced+groups, random forest, XGBoost, decision tree, logistic regression—same train/test split for fair comparison.

### Predictions deliverable

`notebooks/best_model_predictions_total_medals.csv` — **2,393** rows, **18** test years, pooled all-WDI tuned Ridge vs. tuned RF (whichever lower MAE that year).

---

## Discussion

**Why random forest wins on athletes sent.** Sending athletes is smoother and more tightly linked to national capacity (population, income, health, and education spending) than counting rare medal events. Tree ensembles capture **thresholds and interactions**—for example, health and education indicators rising together with wealth—without requiring linear additivity. That matches the notebook’s importances and the large gain over the median in most years for `athlete_count`.

**Why medal totals resist improvement.** Medals are **count data with many zeros** and a few very large values. A model that predicts two medals when the truth is zero is penalized lightly compared to missing a 30-medal outlier; conversely, medians and zeros are hard to beat under MAE. The lag baseline shows that **persistence** (last Games’ total) explains much of the predictable variation, leaving limited room for WDI alone on the outer year—especially across Summer/Winter cycles.

**Role of population and GDP.** The midterm drop in R² when removing direct scale indicators (0.673 → 0.171 for Ridge) shows that **explicit size and wealth** dominate single-year prediction. The final pipeline still finds that **other WDI** helps Ridge in most years once scale is already in the model—aligned with the professor’s request to include population and GDP **and** test whether additional indicators matter.

**Within-tier models.** Fitting separate models for similar countries targets stakeholder questions like “among mid-sized economies, who punches above weight?” Tier models often beat pooled other-WDI on matched delegations, but **tier medians** stay strong when samples are small. That is expected: shrinkage toward a group typical outcome is a powerful strategy when N per tier per year is low.

**Are these models useful for NOCs?** For **planning delegation size**, economic indicators plus tuned random forest give **directionally useful** errors (notebook: RF vs. median in 15/18 years). For **medal budgeting**, errors are still large; predictions are better read as **relative** rankings or scenarios than as exact medal counts. Classification of “any medal” (midterm F1 0.87) remains more decision-ready than precise medal regression.

**Surprises and uncertainty.** Tuned Ridge underperformed tuned random forest on total medals overall, but remained competitive in some individual years. Negative mean R² across heterogeneous years does not mean the model is useless in every year—it warns against averaging a single R² number across Winter and Summer Games. We do not claim causal effects; WDI and medals are jointly driven by development and sports investment.

---

## Future Work

- **Pre-Games forecasting:** Fix an information date and use only WDI vintage available before each Olympics.  
- **Expand tuning** to Lasso and gradient boosting with the same inner-year cross-validation protocol.  
- **Count models:** Poisson/negative binomial or hurdle models for medals; separate Summer-only panels.  
- **Stakeholder dashboards:** Actual vs. predicted tables by tier for NOCs (exported predictions are a start).  
- **Classification across years:** Repeat any-medal logistic models under temporal CV.  
- **Hosting and sport mix:** Add host-nation indicators and sport-specific participation where data allow.

---

## Conclusion

We combined World Bank indicators with multi-year Olympic outcomes under a temporal validation design with **population and GDP in the model**, **comparisons by population–wealth groups**, and **multiple Olympic years**. Random forests—especially for **athletes sent**—are our strongest flexible models; **Ridge** remains a strong, interpretable linear benchmark; **medians and lagged totals** set a demanding floor for **medal counts**. The midterm 2016 models remain useful as a compact snapshot, but the final results come from the temporal notebook and exported predictions. Economic conditions clearly relate to Olympic capacity; translating that into precise medal forecasts still needs better targets, count-aware models, and stricter timing of inputs.

## Use of AI

We hereby acknowledge that we used ChatGPT to help aid sentence structure and improve language throughout this project. We used AI to generate language when deciding on challenges and stakeholders. We also used AI to help decide the structure of our future work. Last we used ChatGPT to help fix our GitHub markdown formatting wherever we felt it was necessary.[^chatGPT]

---

## References

[^1]: Andrew B. Bernard and Meghan R. Busse, "Who Wins the Olympic Games: Economic Resources and Medal Totals," *Review of Economics and Statistics* 86 (2004): 413–417. https://direct.mit.edu/rest/article-abstract/86/1/413/57461/

[^2]: Daniel K. N. Johnson and Ayfer H. Ali, "Coming to Play or Coming to Win: Participation and Success at the Olympic Games," *SSRN* (2000). https://papers.ssrn.com/sol3/papers.cfm

[^3]: George Vagenas and Eleni Vlachokyriakou, "Olympic Medals and Demo-Economic Factors," *Sport Management Review* 15 (2012): 211–217. https://ideas.repec.org/a/eee/spomar/v15y2012i2p211-217.html

[^4]: "STGCN-LSTM for Olympic Medal Prediction," *arXiv* (2025). https://arxiv.org/abs/2501.17711

[^5]: International Olympic Committee, Olympic Solidarity. https://www.olympics.com/ioc/olympic-solidarity

[^olymp]: Olympedia / CRAN olympicAthletes package: https://cran.r-project.org/web/packages/olympicAthletes/index.html

[^wdi]: World Development Indicators: https://databank.worldbank.org/source/world-development-indicators

[^chatGPT]: ChatGPT: https://chatgpt.com/
