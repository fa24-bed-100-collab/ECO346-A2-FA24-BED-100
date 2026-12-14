# ECO346 Assignment 2 (Fall 2026), Section B

**Student:** Ibrahim  
**Registration No.:** FA24-BED-100  
**Focus country:** Guatemala (GTM)  
**Group:** Guatemala, Bangladesh, Qatar, Uruguay, Mauritania, plus Pakistan (benchmark)  
**Language:** Python (pandas, numpy, matplotlib, scipy, statsmodels)

## Repository structure

- `code/a2_fa24_bed_100.py`: full script (reads data directly from the course repository)
- `figures/`: all figures in SVG
- `README.md`: this file

Sample sizes: cross-section = 137 countries; panel = 141 countries.

---

## Question 1: Ranking the world three ways

![Figure 1](figures/fig1_slopegraph.svg)

**World ranks of Guatemala (of 137):**

| Index | Rank |
|-------|------|
| I1 (arithmetic, 5 indicators) | TODO |
| I2 (geometric, 5 indicators) | TODO |
| I3 (arithmetic, 6 indicators) | TODO |

**Written answer (about 120 words):**

TODO. Cover these points in your own words:
- Which change moved your countries' ranks more: I1 to I2 (formula) or I1 to I3 (indicators)? Back it up with the rank changes from `results.txt`.
- Why? Link it to how the indicators are correlated.
- End with one caveat on what a reader of a single league table should not conclude.

---

## Question 2: How the indicators move together

![Figure 2a](figures/fig2a_heatmap.svg)
![Figure 2b](figures/fig2b_profiles.svg)

**Least correlated indicator:** TODO

**Written answer (about 120 words):**

TODO. Cover these points in your own words:
1. What the least-correlated indicator implies for an index that includes it.
2. One of your countries whose profile departs from the heatmap pattern, and how.
3. Why you chose small multiples (or parallel coordinates): what comparison it makes easy and what it makes hard.

---

## Question 3: One country, four views (Guatemala)

![Figure 3](figures/fig3_four_views.svg)

- **Base year:** TODO
- **Average annual growth rate, 1950 to 2022:** TODO % (100 x (ln y2022 - ln y1950) / 72)

**Written answer (about 150 words):**

TODO. Cover these points in your own words:
1. Which of panels (a) and (b) gives the truer picture of growth, and why.
2. Why you chose your base year, and how a different one would change what a reader sees.
3. Moving average versus HP trend in 2018 to 2022, and why they behave differently at the end of the sample.

---

## Question 4: Your countries among the world's trajectories

![Figure 4a](figures/fig4a_spaghetti.svg)
![Figure 4b](figures/fig4b_event_time.svg)
![Figure 4c](figures/fig4c_sigma.svg)

- **Doubling year of Guatemala:** TODO
- **SD of log GDP per capita, six countries:** 1950 = TODO; 2022 = TODO

**Written answer (about 150 words):**

TODO. Cover these points in your own words:
1. Did your six countries converge or diverge since 1950, and how does that compare with the world as a whole?
2. What Figure 4b shows that Figure 4a hides.
3. The caveat that a group of only six countries puts on any convergence conclusion.

---

## How to reproduce

```bash
pip install pandas numpy matplotlib scipy statsmodels
cd code
python a2_fa24_bed_100.py
```
