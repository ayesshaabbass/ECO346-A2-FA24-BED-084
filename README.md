# ECO346 Assignment 2, Fall 2026 (Section B)

**Registration number:** FA24-BED-084

**Focus country:** Barbados (BRB)

**Other countries:** El Salvador (SLV), Thailand (THA), Ireland (IRL), Malawi (MWI), plus Pakistan (PAK) as the common benchmark

**Language:** Python (Google Colab / Jupyter)

The code is in `code/eco346_a2_084.ipynb` and the figures are in `figures/` as SVG files.

**Note on standard deviations:** all standard deviations in Question 4 are sample standard deviations (divisor n − 1).


## Question 1: Ranking the world three ways 

![Figure 1](figures/fig1_slopegraph.svg)

**World ranks of my focus country (Barbados), out of 137:** I1 = **78**, I2 = **77**, I3 = **72**

Changing the ingredients moved ranks more than changing the formula. The formula change (I1 → I2) is small because the five indicators are highly correlated: in my heatmap, life expectancy and GDP per capita have a Spearman correlation of 0.86. A country strong on one tends to be strong on the others so averaging them differently barely changes the order. Adding women's labour force participation (I1 → I3) matters more because it is uncorrelated with the rest (between −0.07 and 0.13). Pakistan, with a score of only 0.24, fell 12 places while Barbados rose 6. 
Caveat: A rank gives only an order, not the distance between countries. Barbados (78th) and Thailand (71st) are seven places apart yet their I1 scores differ by just 0.03 (0.774 against 0.800). Ranks also depend on which indicators are chosen.



## Question 2: How the indicators move together

![Figure 2a](figures/fig2a_heatmap.svg)

![Figure 2b](figures/fig2b_profiles.svg)

**Least correlated indicator:** women's labour force participation (`lfp_female`)

**(i)** Women's labour force participation is the least correlated indicator, with correlations between −0.07 and 0.13 against the others. The other five indicators mostly measure overall development, so adding it brings in new information and the index no longer measures a single thing. Pakistan, for example, fell 12 places when it was added.

**(ii)** Malawi breaks the pattern. Ireland scores 1.00 on GDP per capita and 0.78 on tertiary enrollment, against Malawi's 0.42 and about 0.03. Yet on women's labour force participation Malawi (0.585) is almost level with Ireland (0.598).

**(iii)** Parallel coordinates make it easy to compare the six countries on one indicator such as Malawi and Ireland on tertiary enrollment. They make it hard to separate Barbados, Thailand and Ireland on under-5 survival, where the lines overlap and every country at women's labour force participation, where the points bunch together.



## Question 3: One country, four views (Barbados)

![Figure 3](figures/fig3_barbados_four_views.svg)

**Base year:** 1950
**Average annual growth rate of GDP per capita, 1950–2022:** 1.70% (100 × (ln y2022 − ln y1950) / 72)

**(i)** Panel (b), The log axis gives the truer picture of growth because equal percentage changes look equal and a straight line means a constant growth rate. Barbados's GDP per capita tripled between 1950 and 1970 (about 5.5% a year) which appears as a steep, nearly straight line on the log axis, followed by much slower growth (about 1.5% a year from 1970 to 1989).

**(ii)** I chose 1950, the first year of the data, so panel (c) starts at 100 and ends near 341: Barbados is 3.4 times richer than in 1950. With 1990 as the base, 1950 would show about 26 and 2022 about 89 so a reader would conclude that Barbados is below its 1990 level. The base year shapes the message.

**(iii)** The centered moving average ends in 2020 because it needs two years on each side, while the HP trend runs to 2022. When the actual series fell sharply in 2020 (log GDP from 9.396 to 9.258), the HP trend only slid gently (9.346 in 2019 to 9.310 in 2022) because λ = 100 penalizes sudden changes in the trend.



## Question 4: Your countries among the world's trajectories

![Figure 4a](figures/fig4a_spaghetti.svg)

![Figure 4b](figures/fig4b_event_time.svg)

![Figure 4c](figures/fig4c_sigma.svg)

**Doubling year of Barbados:** 1966
**Standard deviation of log GDP per capita across my six countries:** 1950 = **0.86**, 2022 = **1.29**

**(i)** My six countries diverged and so did the world. The standard deviation of log GDP per capita rose from 0.86 to 1.29 for my group and from 0.94 to 1.27 for all 141 countries, so incomes became more dispersed not less. My group's standard deviation rose more (0.43 against 0.33): it started below the world level and ended slightly above it.

**(ii)** Figure 4b lines countries up by a common milestone, the year their income doubled rather than by calendar year, so it shows how fast each grew afterwards. Twenty-five years after doubling, Thailand's index was 364 and Ireland's 315, but Barbados's only 179: it grew quickly at first and then stalled. Figure 4a hides this because the countries doubled in very different years (1966 to 2009).

**(iii)** Six countries is a small, non-random group, so one or two extremes can move the standard deviation a lot; here Ireland (richest) and Malawi (poorest). A different set of six might give a different result, so this says little about whether the world converged.
