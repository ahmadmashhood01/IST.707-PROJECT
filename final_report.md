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

Our original report recorded the following regression baselines for total medals across 51 test countries. These are retained as historical results rather than directly compared with the final temporal experiments.

| Baseline | R² | MAE | RMSE |
| --- | ---: | ---: | ---: |
| Training mean | -0.004 | 6.78 | 12.21 |
| Random uniform prediction | -29.31 | 58.62 | 67.07 |

For any-medal classification, always predicting no medal achieved accuracy of 0.608 and F1 of 0.000.

### Final temporal baseline

The final notebook uses the historical median for the relevant Games type, falling back to the overall training median when that type has not yet appeared. This baseline uses only earlier Olympic outcomes. The 23 held-out calendar years span 1972–2026, with 2,976 test delegation-years per target. Metrics are calculated within each year and averaged equally across years.

| Outcome | MAE | RMSE | Mean R² |
| --- | ---: | ---: | ---: |
| Athletes sent | 39.6638 | 81.9124 | -0.1876 |
| Total medals | 4.0997 | 11.5292 | -0.1650 |
| Medals per athlete | 0.0478 | 0.1581 | -0.2981 |

The median is particularly important for medal outcomes because many countries win few or no medals. A more complicated model must demonstrate an improvement rather than simply produce plausible rankings.

---

## Best Model Performance

### Midterm snapshot

The original 2016 report identified Ridge regression with 33 indicators as its strongest regression model (R² = 0.673, MAE = 3.71, RMSE = 6.97). Logistic regression for any medal achieved accuracy of 0.902 and F1 of 0.872. These results are retained from the midterm report; the final notebook focuses on regression and does not repeat classification.

### Final tuned comparison

All five model families were tuned separately for each target. The following table reports mean annual MAE and RMSE from Part 5 of the final notebook, on identical held-out records. Bold values identify the lowest error in each column, including the baseline.

| Model | Athletes MAE | Athletes RMSE | Medals MAE | Medals RMSE | Medals/athlete MAE | Medals/athlete RMSE |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Training median | 39.6638 | 81.9124 | **4.0997** | 11.5292 | **0.0478** | 0.1581 |
| Ridge | 2694.9870 | 37214.4536 | 239.5489 | 3292.0768 | 0.8706 | 11.5810 |
| Lasso | 540.5218 | 6967.6597 | 6.2032 | 12.6713 | 0.0570 | **0.1466** |
| Decision tree | 35.7115 | 62.8376 | 4.4546 | 10.5818 | 0.0510 | 0.1572 |
| Random forest | **30.2658** | **48.7381** | 4.1517 | **8.2321** | 0.0492 | 0.1482 |
| Gradient boosting | 31.3798 | 50.8350 | 4.1131 | 8.3145 | 0.0500 | 0.1474 |

Random forest is the strongest tuned model for athletes sent, reducing MAE by approximately 23.7% and RMSE by 40.5% compared with the median. For total medals, gradient boosting has the lowest MAE among learned models, but the median remains slightly better. Random forest has the lowest medal RMSE, approximately 28.6% below the baseline. For medals per athlete, no tuned model beats the median on MAE; Lasso has the lowest RMSE in this initial tuned comparison. The later clipping experiment improves the linear models further.

Mean annual R² for tuned random forest is -0.2454 for athletes, -0.1939 for medals and -0.0636 for medals per athlete. Gradient boosting achieves -0.1179 for medals, and tuned Lasso achieves 0.0439 for medals per athlete. These results show that lower MAE or RMSE does not necessarily imply higher average R²: each year's variance differs, and low-variance editions can strongly penalize errors. We do not claim consistently accurate historical predictions based on the error improvements alone.

---

## Problems and Challenges

- **Changing data coverage:** The latest executed notebook reports 13,671 merged rows and 74 columns, 3,146 Olympic rows matched to WDI and 54 unmapped records. The usable panel contains 3,233 observations across 26 calendar years (the first three are initial training years). These saved counts supersede older figures in the earlier dataset description; the join count and usable-panel count measure different things because eligibility requires a mapped code, not a successful WDI match.
- **Missing economic data:** Coverage filtering and training-median imputation retain delegations with incomplete indicators. In particular, the 2026 forest diagnostics show identical athlete predictions of about 5.17 for several major delegations, indicating that the available inputs did not distinguish them adequately. The exact cause requires further coverage auditing.
- **Extreme economic values:** Zimbabwe's 2008 exchange rate is approximately 6.72 billion local currency units per US dollar, compared with a training 99th percentile of 2,985.93. Such values can cause severe linear extrapolation even after standardization.
- **Small tiers:** 146 usable observations lack a tier assignment. Separate models require at least 25 training observations across three years; this limits the eligible comparison sample.
- **Timing:** Historical models use Games-year WDI values, which may not have been available before competition. The retrospective projections use earlier observation years but not archived publication vintages.
- **Outcome definitions:** Calendar years through 1992 combine Summer and Winter results. Medals per athlete is a delegation-level ratio, not an individual probability of winning a medal. Athlete counts and medal records should be audited against the source before operational use.

---

## Experiments

### Evaluation protocol

We moved from the midterm's single 2016 holdout to expanding-window validation. The first three years (1960, 1964 and 1968) initialize training; each subsequent Olympic calendar year is tested once. All earlier years are available for training. For tuning, the latest training year is reserved for inner validation, with earlier years used to fit candidates. The lowest validation MAE determines the configuration, which is refitted on the complete outer training set before testing. No outer test outcomes are used to select that fold's parameters.

Economic indicators must have at least 80% coverage in the relevant training window. Median imputation and standardization are fitted on training data only. Games-type indicators distinguish Summer, Winter and combined calendar years. The notebook verifies identical country-year keys across models within each comparison. MAE, RMSE and R² are calculated per edition and averaged equally, rather than pooling all rows into one metric.

### Experiment 1: Fixed-parameter model families

We compare five algorithms spanning regularized linear models, a single decision tree, bagged trees and boosted trees. Each is evaluated with size-and-wealth indicators only, other WDI only, all WDI, and within-tier other WDI. Size and wealth include population, GDP, GDP per capita and GNI per capita when coverage permits.

| Model | Initial settings | Athletes MAE | Medals MAE | Medals/athlete MAE |
| --- | --- | ---: | ---: | ---: |
| Ridge | alpha=100 | 2761.2841 | 249.7669 | 0.7267 |
| Lasso | alpha=0.02; standardized target | 540.3358 | 5.8220 | 0.0560 |
| Decision tree | depth=4; leaf=8 | 39.1460 | 5.1653 | 0.0545 |
| Random forest | 40 trees; depth=7; leaf=5; max_features=0.7 | 32.7595 | 4.5171 | 0.0499 |
| Gradient boosting | 60 trees; rate=0.05; depth=2; leaf=8 | 38.3618 | 5.0359 | 0.0537 |

These are pooled all-WDI results. The fixed forest beats the median in 19 of 23 years for athletes, 11 for medals and 10 for medals per athlete.

### Experiment 2: Additional indicators and economic tiers

We test whether adding other WDI improves on size and wealth alone, and whether separate tier fits improve on pooled other-WDI models. The 16 tiers combine four population bands (under 1M, 1–15M, 15–50M, 50M+) and four GDP-per-capita bands (under $2,500, $2,500–15,000, $15,000–30,000, $30,000+). Missing grouping values are forward-filled from earlier valid observations.

| Model | Years improved: athletes / medals / ratio (of 23) | Tiers improved: athletes / medals / ratio (of 16) |
| --- | --- | --- |
| Ridge | 12 / 9 / 21 | 9 / 12 / 9 |
| Lasso | 15 / 7 / 18 | 9 / 9 / 7 |
| Decision tree | 13 / 13 / 18 | 10 / 11 / 11 |
| Random forest | 20 / 15 / 18 | 9 / 11 / 9 |
| Gradient boosting | 17 / 16 / 19 | 11 / 11 / 9 |

The tier median achieves MAE of 24.7806 athletes, 2.4686 medals and 0.0397 medals per athlete, beating all fixed within-tier learned models on their matched sample. These values cannot be directly compared with pooled scores because the eligible records differ.

### Experiment 3: Systematic hyperparameter tuning

Small grids are searched exhaustively and larger grids use eight seeded random candidates. All five families are tuned for all three outcomes under the same inner-year protocol.

| Model | Search space | Candidates per fold and target |
| --- | --- | ---: |
| Ridge | alpha: 1, 10, 100, 1000 | 4 |
| Lasso | alpha: 0.001, 0.01, 0.02, 0.1, 1 | 5 |
| Decision tree | depth: 3, 4, 5, 10, unlimited; leaf: 1, 5, 8, 10 | 8 of 20 |
| Random forest | trees: 40, 80, 120; depth: 5, 7, 10, unlimited; leaf: 1, 3, 5 | 8 of 36 |
| Gradient boosting | trees: 40, 60, 100; rate: 0.01, 0.05, 0.1; depth: 2, 3, 5 | 8 of 27 |

This design evaluates 2,277 inner candidate fits (33 candidates × 3 outcomes × 23 folds), excluding refits and robustness runs. Forest max_features remains 0.7; boosting leaf size remains 8. Randomized searches use seed 42. Parameters vary by year and target, rather than selecting one configuration using future outcomes. For example, total-medal Ridge selects alpha=1000 in 12 folds, 100 in eight, 10 in two and 1 in one. The athlete decision tree selects unlimited depth with leaf size five in 11 folds. Complete selected configurations are exported by the notebook to `all_family_selected_params.csv`; frequencies are in `all_family_parameter_frequency.csv`. The saved display truncates this table, so not every selected configuration is visible in the uploaded notebook.

The tuned results are reported in Best Model Performance. Tuning improves the forest and boosting athlete and medal MAEs but does not eliminate the linear-model failures. Tuning is applied to pooled all-WDI models, not separately to every tier or feature variant.

### Experiment 4: Robustness to extreme indicators

We clip economic predictors to the training 1st and 99th percentiles, apply those bounds to validation and test inputs, and re-tune Ridge and Lasso. No delegations are removed and Games-type indicators are unchanged.

| Model | Athletes MAE before → after | Medals MAE before → after | Ratio MAE before → after |
| --- | --- | --- | --- |
| Ridge | 2694.9870 → 47.5460 | 239.5489 → 5.7534 | 0.8706 → 0.0542 |
| Lasso | 540.5218 → 50.4492 | 6.2032 → 6.0952 | 0.0570 → 0.0550 |

Clipped Ridge achieves ratio RMSE of 0.1445 and mean R² of 0.0996, improving on the initial tuned ratio results on those metrics, although the median still wins on MAE. The notebook also refits the forest to measure sensitivity to clipping test inputs without changing its training data.

### Experiment 5: Country-level residuals

We calculate actual minus predicted outcomes from held-out forest predictions and rank residuals within each year. Persistent Summer medal underperformance relative to the model includes Brazil (-32.96 medals on average) and India (-28.29), each across eight appearances. Norway exceeds Winter medal expectations by 17.36 medals on average across nine appearances. These are model-relative differences, not direct measures of spending efficiency.

### Experiment 6: Retrospective 2024 and 2026 projections

Both projections use a common 2022 cutoff, the latest available indicator observations through that year and the most recent same-season roster (2020 Summer or 2022 Winter). Forest parameters are the most frequently selected historical configuration for each count target through the cutoff. Predictions are compared with actual outcomes only for matched countries, using unrounded expected counts for metrics.

| Games | Outcome | Matched countries | MAE | RMSE | R² | Predicted total | Actual total |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| 2024 Summer | Athletes | 196 | 24.446 | 42.897 | 0.738 | 12306.690 | 8707 |
| 2024 Summer | Medals | 196 | 2.823 | 5.796 | 0.840 | 1136.772 | 990 |
| 2026 Winter | Athletes | 79 | 11.773 | 18.579 | 0.862 | 2768.636 | 2531 |
| 2026 Winter | Medals | 79 | 2.249 | 3.929 | 0.811 | 366.007 | 345 |

These are retrospective conditional forecasts, not forecasts documented as having been issued in 2022. One of 197 projected Summer countries and six of 85 projected Winter countries lack matched actuals. Totals apply only to the matched sample. No matched-sample baseline is reported for this experiment, so the high R² values do not establish superiority over historical persistence.

### Experiment 7: 2028 Summer projections

The final model uses Olympic observations through 2026, the 2024 Summer roster of 197 countries and the latest available WDI observations (up to 2025). The top five countries by projected medal count are shown below.

| Country | Projected athletes | Projected medals |
| --- | ---: | ---: |
| United States | 477 | 110 |
| China | 370 | 82 |
| Great Britain | 374 | 50 |
| France | 388 | 48 |
| Germany | 386 | 44 |

These are rounded conditional estimates, not guaranteed medal totals. Clipping forecast inputs reduces the United States and China medal expectations by approximately 35 and 21 respectively, showing substantial sensitivity even for the forest. The model does not enforce a global medal supply or predict qualification.

Supporting outputs are generated by `olympic_economics_final_report.ipynb`, including `all_family_tuned_summary.csv`, `all_family_tuned_predictions.csv`, `all_family_tuning_trials.csv`, `robust_linear_summary.csv`, `olympic_predicted_vs_actual.csv` and `olympic_2028_projections.csv`.

---

## Discussion

### Why random forest performs well for delegation size

Delegation size is related to national capacity, but the relationship is unlikely to be linear across countries. A larger population creates a bigger potential athlete pool, while income, infrastructure and development may determine whether that pool can be supported. Random forest can represent thresholds and interactions without imposing a constant marginal effect. Averaging trees also reduces the instability of individual decision trees. This is consistent with the fixed forest improving athlete MAE in 20 of 23 years when other WDI is added to size and wealth, and the tuned forest reducing both MAE and RMSE relative to the median. Gradient boosting is close, suggesting nonlinear structure matters more than the particular ensemble alone.

### Why medal outcomes are harder

A large delegation creates opportunities, but medals depend on sport-specific talent, competition, training systems and event availability. Many countries win zero medals, so the median is difficult to beat on MAE. The forest's lower medal RMSE suggests it better handles some large errors, while gradient boosting's slightly lower MAE suggests a different trade-off. Neither beats the median on average absolute medal error. For NOCs, this means that the choice of model depends on whether typical country-level error or avoiding large misses matters most. For smaller delegations, a simple baseline may be preferable to a complex model that routinely predicts medals they do not win.

### Why the linear models struggled

The most surprising finding is the size of the Ridge and Lasso errors, especially given Ridge's strong midterm result. Standardization does not bound a test value: an exchange rate far outside the historical range can still produce an enormous standardized value and a large linear prediction. Regularization alone cannot prevent this. The Zimbabwe example and the sharp improvement after clipping support this explanation, although they do not establish that a single observation caused all failures. Clipped Ridge becomes competitive for ratio RMSE and R², showing that linear models should not be dismissed solely because of their unbounded-input results. Forests generally avoid linear extrapolation because predictions are averages of training outcomes, but their predictions can still change substantially when extreme values cross split thresholds.

### What additional indicators and tiers tell us

Average surviving children per mother repeatedly ranks highly outside the size-and-wealth block. In Ridge it has a negative median coefficient for all three targets, with consistent sign across 23 folds. Population density, population growth, fertility and urbanization also appear prominently. These variables may act as proxies for demographic transition, development and access to infrastructure rather than directly determining sports performance. Correlated predictors and split-importance bias prevent us from treating the rankings as causal evidence.

Adding other WDI frequently helps the forest and boosting models, but the Ridge results demonstrate that improvement counts alone can conceal rare catastrophic errors. Tier-specific fits improve on pooled other-WDI in several groups, yet none beats the tier median overall on MAE. Narrow groups reduce differences in scale but also reduce training sample sizes. This supports using economic tiers as descriptive peer benchmarks rather than assuming a separate complex model is always more accurate.

### What the retrospective forecasts reveal

The 2024 and 2026 retrospective forecasts explain substantial variation among matched countries, but aggregate athlete predictions are about 41.3% and 9.4% too high respectively. Medal totals are about 14.8% and 6.1% too high. High R² therefore coexists with systematic overprediction. France's 2024 athlete prediction was 349 versus 492 recorded, and Italy's 2026 prediction was 105 versus 176 recorded. Hosting is a plausible missing factor, but these examples alone cannot establish a host effect. Norway's persistent Winter medal residual and the underperformance of Brazil and India also suggest that national economic scale cannot capture sport specialization or sporting institutions.

The strong retrospective scores should not be confused with the negative mean historical R². The retrospective exercise uses latest available earlier indicators and only two recent editions, while historical evaluation averages 23 distinct years and includes early combined-calendar years and potentially sparse recent inputs. The near-constant 2026 historical forest predictions are particularly important: better data availability in the retrospective input construction may help explain the difference, but an explicit coverage comparison is needed to confirm this.

### Stakeholder usefulness and limits

NOCs and sports ministries can use delegation forecasts as rough planning benchmarks, especially when comparing countries with similar resources. Olympic Solidarity and researchers could use persistent residuals to identify countries for further investigation. However, a negative residual does not demonstrate inefficient spending, and a positive residual does not prove that a country's policies caused success. Medal forecasts should be presented as scenarios rather than funding guarantees. The 2028 sensitivity results reinforce the need for uncertainty estimates and checks of input quality before using rankings in decisions.

---

## Future Work

1. **Audit data and timing:** Verify participation and medal definitions against source records, investigate the near-constant 2026 historical predictions, and use archived WDI publication vintages available before each Games.
2. **Improve baselines:** Compare forecasts with previous same-season outcomes and historical averages on identical country-year samples, including the 2024 and 2026 retrospective tests.
3. **Improve medal modeling:** Test Poisson, negative binomial and hurdle models to account for zeros and count distributions. Evaluate whether nonnegative constraints improve historical linear predictions.
4. **Expand predictors:** Include host status, prior sporting performance, sport mix, qualification and direct sports investment where reliable data are available. Compare Summer-only and Winter-only models.
5. **Improve validation:** Use multiple chronological inner validation years, report complete parameter selections and quantify variation across editions. Extend systematic tuning to feature-block and tier models, and revisit any-medal classification under temporal validation.
6. **Improve stakeholder outputs:** Add prediction intervals, bias calibration, constrained medal allocations and dashboards showing residuals, indicator vintages and uncertainty rather than presenting point forecasts alone.

---

## Conclusion

Our final experiments expand the midterm's 2016 analysis to 23 held-out Olympic calendar years, five systematically tuned model families and three regression outcomes. Random forest is the strongest tuned delegation-size model by MAE and RMSE, while the historical median remains the strongest MAE baseline for medals and medals per athlete. Gradient boosting is the closest learned medal model on MAE, and random forest reduces large medal errors as measured by RMSE. Clipping extreme inputs substantially improves linear-model reliability. Additional WDI indicators and economic tiers offer useful information, but their benefits are not uniform. The retrospective 2024 and 2026 projections show promising cross-country predictive relationships alongside aggregate overprediction. The 2028 projections provide a conditional planning scenario, not a definitive medal table. Our results support using economic conditions to contextualize Olympic performance while recognizing that sport-specific factors, data quality and forecast timing remain essential.

## Use of AI

We acknowledge using ChatGPT to assist with sentence structure, language, stakeholder and challenge descriptions, future-work organization, GitHub Markdown formatting, and updating the written results and discussion from the executed notebook. The reported final metrics come from the saved notebook outputs; no new experiments were performed for this report revision.[^chatGPT]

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
