<h1 align="center">Hi, I'm Raúl 👋</h1>

<p align="center">
  <em>Senior Data & Business Analyst · Supply Chain & Operations · FinOps</em><br/>
  10+ years turning complex data into decisions that move the business forward.
</p>

<p align="center">
  🟢 <strong>Actively seeking full-time roles</strong>: Senior Data/Business Analyst, Operations/Supply Chain Analyst, or Inventory/Demand Manager
</p>

---

## 🙋 About me

- 📊 10+ years in **FinOps, supply chain, and operations analytics** at Texas Instruments
- 🎓 **MS in Business Analytics** candidate at Baruch College (Zicklin), graduating December 2026
- 🧰 I build end-to-end pipelines, from raw API data to production dashboards and statistical models
- 🤝 Always open to connecting, collaborating, or discussing analytics problems

---

## 🛠️ Tech stack

![SQL](https://img.shields.io/badge/SQL-025E8C?style=flat-square&logo=postgresql&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![R](https://img.shields.io/badge/R-276DC3?style=flat-square&logo=r&logoColor=white)
![BigQuery](https://img.shields.io/badge/BigQuery-4285F4?style=flat-square&logo=google-cloud&logoColor=white)
![Tableau](https://img.shields.io/badge/Tableau-E97627?style=flat-square&logo=tableau&logoColor=white)
![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=flat-square&logo=powerbi&logoColor=black)
![Looker](https://img.shields.io/badge/Looker%20Studio-4285F4?style=flat-square&logo=google&logoColor=white)
![Excel](https://img.shields.io/badge/Excel-217346?style=flat-square&logo=microsoft-excel&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white)
![dbt](https://img.shields.io/badge/dbt-FF694B?style=flat-square&logo=dbt&logoColor=white)
![dbdiagram](https://img.shields.io/badge/dbdiagram-4A90D9?style=flat-square&logo=databricks&logoColor=white)
![SAP](https://img.shields.io/badge/SAP-0FAAFF?style=flat-square&logo=sap&logoColor=white)

---

## 📈 Skills at a glance

| Category | Tools |
|---|---|
| **Languages** | Python · R · SQL |
| **BI & Visualization** | Tableau · Looker Studio · Power BI · ggplot2 · Quarto |
| **Cloud & Data Platforms** | BigQuery · Google Cloud Functions · dbt |
| **Statistical & ML Methods** | Random Forest · Logistic Regression · Monte Carlo Simulation · Bootstrap Inference · OLS · Quantile Regression · Spatial Analysis · Survey Weighting |
| **Data Engineering** | Socrata API · Census API · Wikidata API · Kimball Star Schema · Web Scraping |
| **Enterprise Tools** | SAP · Excel · GitHub · dbdiagram |

---

## 🗂️ Projects by Industry

> 📝 **A note on audience:** most of the projects below are written for a technical audience, with the methods and code up front. I'm working on companion versions aimed at non-technical stakeholders (shorter, results first, built around the decision someone has to make). The first ones are in the pipeline below.

### ⚡ Energy & Utilities

#### 📌 [Tomorrow's Sun, Today's Plan: Forecasting Solar Power for California's Grid](https://github.com/RaulSolaNavarro/caiso-solar-forecast)
**Business question:** Can a model built only on free public data forecast tomorrow's solar output as well as the grid operator's own forecast, and what is a smaller error worth?

Builds an hourly day-ahead solar forecast for the California grid (CAISO) using only what is known by the 10 a.m. bid deadline the day before: 19 inputs from weather forecasts, sun position, and solar output from two or more days earlier. Compares six model types (straight-line models, a single tree, nearest neighbors, a random forest, and boosted trees) on four time-ordered validation blocks, then scores the winner once on 2,457 held-out daylight hours (April to October 2026). The random forest averages a 3.29% miss against 3.54% for CAISO's published forecast, a statistical tie because the 95% bootstrap range for the gap touches zero, and 66% lower than a simple "same as two days ago" guess. Backup power to cover 95 of 100 daylight hours is 2,260 MW against 3,700 MW for the simple guess (CAISO's own forecast needs 1,980 MW). At CAISO's average day-ahead price, each point of error is worth about $41M a year, which sizes the gap to the simple guess at about $260M a year. That is a size against a deliberately simple benchmark, not a savings promise. Five hypotheses with pass rules were saved before the test, and all five were supported. Limits: the test period has no winter, CAISO does better in spring, and the test dates had been scored once before for the first model, so the final test is a second look. Part of a five-person team project. ([Code](https://github.com/RaulSolaNavarro/caiso-solar-forecast) · [Deck (PDF)](https://github.com/RaulSolaNavarro/caiso-solar-forecast/blob/main/deck/capstone3/Capstone3_Deck_6min_round2.pdf) · [Models and results notebook](https://github.com/RaulSolaNavarro/caiso-solar-forecast/blob/main/notebooks/Capstone3_Models_and_Results.ipynb))

`Python` · `pandas` · `scikit-learn` · `Random Forest` · `Ridge Regression` · `Time-Ordered Validation` · `Bootstrap Inference` · `Forecasting` · `EIA Grid Data` · `Open-Meteo API` · `CAISO Market Data` · `Google Colab` · `reveal.js`

*BUS 9430 · Business Analytics Project Management · Fall 2026*

---

### 🚚 Supply Chain & Logistics

#### 📌 [Global Supply Chain Resilience: Are we in a disruption?](https://raulsolanavarro.github.io/cis9655-supply-chain/)
**Business question:** When a major disruption hits, which US import lanes and ports hold up, and does the type of disruption decide the answer?

Combines three public sources across four disruptions since 2021 (West Coast port congestion, the Panama Canal drought, Red Sea rerouting, and renewed 2026 pressure): the NY Fed's Global Supply Chain Pressure Index, Census imports from China by port of unlading, and BTS port indicators for 9 major US ports. The disruption type decided which lane held up. Port congestion pushed cargo east: the East and Gulf Coast share of China imports rose 8.4 points as 103 ships waited off LA-Long Beach. Canal and Suez shocks pulled it slightly back west, with no port backlog and almost no movement in the global index. 2026 fits neither pattern. Pressure is at its highest since 2022, but ports are near record-low backlogs and import volumes are flat while the Shanghai-LA freight rate tripled, which points to an upstream cost shock rather than congestion at US docks. The analysis also tests a leading indicator: the freight rate six months earlier correlates with lane share at r = 0.48 overall, but that comes from one episode (0.82 through 2022, 0.09 after). Delivered as a Tableau Public Story with a reveal.js intro deck. Part of a four-person team project. ([Tableau Story](https://public.tableau.com/views/SupplyChainResilience-Team/Story) · [Code](https://github.com/RaulSolaNavarro/cis9655-supply-chain))

`Python` · `pandas` · `matplotlib` · `Tableau` · `reveal.js` · `Census API` · `Socrata API` · `Time Series` · `Lag Correlation` · `Small Multiples` · `NY Fed GSCPI` · `BTS Freight Indicators`

*CIS 9655 · Data Visualization · Fall 2026*

#### 📌 [NYC Traffic & Road Infrastructure Analysis](https://raulsolanavarro.github.io/nyc-analytics-project-rjsn/)
**Business question:** Does traffic volume drive infrastructure degradation, and does city response time vary by borough?

Integrates NYC 311 Service Requests and DOT Automated Traffic Volume Counts (2020–2025) into a Kimball star-schema data warehouse. Implements a full ELT pipeline using the Socrata API, Google Cloud Functions, BigQuery, and dbt, then surfaces findings through a Looker Studio dashboard.

`SQL` · `BigQuery` · `dbt` · `Looker Studio` · `Python` · `Data Warehousing` · `Kimball` · `NYC Open Data`

*CIS 9440 · Data Warehousing and Analytics · Spring 2026*

---

### 📡 Media & Audience Measurement

#### 📌 [Do Netflix's Rankings and Wikipedia Attention Agree?](https://raulsolanavarro.github.io/intl-streaming-measurement-check/)
**Business question:** How well does a third-party signal (Wikipedia pageviews) agree with Netflix's own weekly Top 10 rankings across international markets?

Reconciles first-party (Netflix Top 10) and third-party (Wikipedia pageviews) viewership signals across six international markets over 12 weeks, covering 378 titles and 641 title-market pairs. Maps titles through Wikidata, loads into BigQuery, and measures market-level agreement with week-level bootstrap confidence intervals. Closes with six measurement recommendations for a media analytics team. ([Code](https://github.com/RaulSolaNavarro/intl-streaming-measurement-check))

`Python` · `BigQuery` · `SQL` · `Tableau` · `Quarto` · `Wikidata API` · `Bootstrap Inference` · `Data Reconciliation`

---

### 🏙️ Urban Analytics & Public Policy

#### 📌 [Is $10,000 Enough? Industrial Land Proximity and the Cost of Living Next to a Facility](https://raulsolanavarro.github.io/nyc-lastmile-logistics/report/)
**Business question:** When a large facility is proposed near homes, what does living next to it cost, and who ends up living closest?

Starts from a live dispute: a developer offered 4,500 Pennsylvania households $10,000 each to accept a 1,300-acre data center. Uses 2020 Census tract data, ACS median household income, and NYC's PLUTO database to map industrial land across all five boroughs and measure distance from every census tract to the nearest industrial lot. Median household income rises with distance (about $64K within a quarter mile, about $90K beyond a mile), a sorting pattern rather than a measured cost. Pairs that with a published Dutch study of 70,684 home sales (de Vor & de Groot, 2011) that found roughly 15% lower prices within 250 meters, fading by about 1.4 miles, to show why a flat payment misses on both distance and who bears the loss. Includes a data correction note: the first version hit an API row limit and overstated coverage gaps, and the published numbers reflect the corrected pull. ([Code](https://github.com/RaulSolaNavarro/nyc-lastmile-logistics))

`R` · `sf` · `tidycensus` · `ggplot2` · `QGIS` · `Socrata API` · `Spatial Analysis` · `Distance-Band Analysis` · `Wilcoxon Rank-Sum` · `NYC Open Data`

#### 📌 [Does Neighborhood Income Affect NYC 311 Resolution Times?](https://raulsolanavarro.github.io/STA9750-2026-SPRING/individual_report_raul.html)
**Business question:** Do lower-income neighborhoods wait longer for city services, and if so, is that driven by differential treatment or by what they report?

Analyzes 12.6 million closed NYC 311 service requests (2022–2025) spatially joined to census-tract income data. The raw gap is real (43% longer for the lowest-income quintile), but OLS, bootstrap confidence intervals, and quantile regression show the disparity is driven by complaint type composition, not differential treatment. Part of a four-person capstone ([joint summary report](https://raulsolanavarro.github.io/STA9750-2026-SPRING/summary_report.html)).

`R` · `sf` · `tidycensus` · `leaflet` · `quantreg` · `Spatial Analysis` · `Regression` · `NYC Open Data`

*STA 9750 · Software Tools for Data Analysis · Spring 2026*

#### 📌 [NYC Restaurant Inspection Analysis](https://raulsolanavarro.github.io/reptalytics/reptalytics_report.html)
**Business question:** What patterns in health code violations and closure rates should restaurant operators and regulators prioritize?

Analyzes over 160,000 NYC Department of Health restaurant inspections (2021–2024), uncovering borough-level grade differences validated with ANOVA, closure rate trends, and the most common violations by cuisine category.

`Python` · `Quarto` · `Data Analysis` · `NYC Open Data` · `Public Health`

*CIS 9650 · Programming Tools for Analytics · Fall 2025*

#### 📌 [Assessing the Impact of SFFA on Campus Diversity](https://raulsolanavarro.github.io/STA9750-2026-SPRING/mp01.html)
**Business question:** How have demographic trends at U.S. colleges shifted following the Supreme Court's affirmative action ruling?

Data-driven analysis of enrollment trends across U.S. institutions following the *Students for Fair Admissions* decision, identifying which institution types and demographics show the strongest signal.

`R` · `Data Analysis` · `Higher Ed Policy`

*STA 9750 · Software Tools for Data Analysis · Spring 2026*

---

### 📊 Marketing & Customer Analytics

#### 📌 [Customer Churn Prediction Analysis](https://raulsolanavarro.github.io/CIS9660-2026-SPRING/churn-report.html)
**Business question:** Which customers are most likely to churn, and what actions should the retention team prioritize?

Binary classification study on telecom customer churn using the Kaggle Telco dataset. Builds and evaluates a logistic regression model with interaction terms, tunes the classification threshold to maximize recall, and translates model coefficients into actionable retention strategies.

`Python` · `Logistic Regression` · `Classification` · `Customer Analytics` · `Telecom`

*CIS 9660 · Machine Learning for Business Analytics · Spring 2026*

---

### 🏅 Sports Analytics

#### 📌 [Home Field Advantage: Forecasting Team USA's Gold Medals at LA 2028](https://raulsolanavarro.github.io/STA9750-2026-SPRING/mp04.html)
**Business question:** How many gold medals should sponsors expect Team USA to win at the 2028 Los Angeles Olympics?

Builds a four-factor model (US baseline, host nation effect, new sport bonus, GDP per capita) from Summer Olympics data scraped from Olympedia. The host effect is estimated for hosts that were already medal powers, since Team USA's situation looks nothing like a small nation's first home Games. Effects come from bootstrap confidence intervals via the infer package, and a 1,000,000-draw Monte Carlo simulation combines them. The model forecasts 74 golds (95% interval 61 to 88). Back-testing against 10 past hosts adds an average miss of 6.6 golds, which widens the range to 54 to 95. Delivered as a fundraising brief for the LA 2028 Organizing Committee.

`R` · `rvest` · `tidyverse` · `infer` · `ggplot2` · `gt` · `Monte Carlo Simulation` · `Web Scraping` · `Bootstrap Inference` · `World Bank API` · `Olympedia` · `Quarto`

*STA 9750 · Software Tools for Data Analysis · Spring 2026*

---

### 👥 Demographics & Social Research

#### 📌 [Who Goes There? US Internal Migration and Congressional Reapportionment](https://raulsolanavarro.github.io/STA9750-2026-SPRING/mp03.html)
**Business question:** Where are Americans moving, what does it mean for congressional representation after 2030, and how should Texas protect its political footprint?

Analyzes American Community Survey migration flow data to identify dominant corridors, quantify Texas's inbound growth, and close with a data-driven advertising strategy for preserving congressional seats.

`R` · `Data Analysis` · `Demographics` · `Migration` · `Political Geography`

*STA 9750 · Software Tools for Data Analysis · Spring 2026*

#### 📌 [Know Your Time: Data-Driven Profiles for a Time-Tracking App](https://raulsolanavarro.github.io/STA9750-2026-SPRING/mp02.html)
**Business question:** How do different demographic groups actually spend their time, and what user profiles should a time-tracking app be built around?

Builds survey-weighted time-use profiles from multiple years of American Time Use Survey microdata, averaging hours per person per day (zeros included) so each activity reflects the whole group, not just the people who did it. Compares groups side by side and turns the differences into product personas for a gamified app. The report was republished after a full correction pass on activity coding, respondent filters, and the averaging method; the original publish date is kept and the republish date is shown in the title block.

`R` · `Survey Weighting` · `Weighted Quantiles` · `gt` · `Quarto` · `Time Use` · `Survey Data`

*STA 9750 · Software Tools for Data Analysis · Spring 2026*

---

## 🔍 Find projects by technology

**Languages**
- Python: Netflix/Wikipedia, NYC Restaurants, Customer Churn, NYC Traffic, Supply Chain Resilience, Solar Forecasting
- R: Industrial Proximity ($10K), NYC 311, SFFA, Time Use, Migration, Olympics
- SQL: Netflix/Wikipedia, NYC Traffic

**BI & Visualization**
- Tableau: Netflix/Wikipedia, Supply Chain Resilience
- Looker Studio: NYC Traffic
- ggplot2 / Quarto: Industrial Proximity ($10K), NYC Restaurants, Olympics, NYC 311, Time Use

**Cloud & Data Platforms**
- BigQuery: Netflix/Wikipedia, NYC Traffic
- dbt: NYC Traffic
- Google Cloud Functions: NYC Traffic

**Statistical & ML Methods**
- Logistic Regression: Customer Churn
- Bootstrap Inference: Netflix/Wikipedia, Olympics, NYC 311
- Monte Carlo Simulation: Olympics
- OLS & Quantile Regression: NYC 311
- ANOVA: NYC Restaurants
- Wilcoxon Rank-Sum Test: Industrial Proximity ($10K)
- Survey Weighting: Time Use
- Spatial Analysis (sf, QGIS): Industrial Proximity ($10K), NYC 311
- Lag Correlation: Supply Chain Resilience
- Random Forest & Ridge Regression: Solar Forecasting
- Time-Ordered Validation: Solar Forecasting

**Data Engineering**
- Socrata API: Industrial Proximity ($10K), NYC Traffic, Supply Chain Resilience
- Web Scraping (rvest): Olympics
- Wikidata / Wikipedia API: Netflix/Wikipedia
- World Bank API: Olympics
- Kimball Star Schema: NYC Traffic
- Census API: Supply Chain Resilience
- EIA grid data, Open-Meteo API: Solar Forecasting

---

## 📬 Connect with me

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/raul-sola-navarro/)
[![Twitter/X](https://img.shields.io/badge/X-000000?style=flat-square&logo=x&logoColor=white)](https://x.com/RaulSolaNavarro)
[![Portfolio](https://img.shields.io/badge/Portfolio-000000?style=flat-square&logo=vercel&logoColor=white)](https://raulsolanavarro.github.io/STA9750-2026-SPRING/)
[![Email](https://img.shields.io/badge/Email-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:raulsolanavarro@gmail.com)

---

<p align="center"><em>Thanks for stopping by! 😊</em></p>
