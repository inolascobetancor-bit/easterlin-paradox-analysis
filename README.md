# Easterlin Paradox Revisited: GDP (PPP) and Life Satisfaction

This project explores the relationship between **income** and **life satisfaction** across countries, inspired by the debate around the **Easterlin Paradox** and the idea of **diminishing marginal returns** of income.

The analysis is **cross-sectional** (a recent snapshot across countries). It focuses on the *shape* of the relationship between **GDP per capita (PPP)** and **life satisfaction** using publicly available data.

## Data

- **Life satisfaction:** World Happiness Report (latest available; reported using a 3-year rolling average)
- **Income proxy:** World Bank — GDP per capita, PPP (current international $), indicator `NY.GDP.PCAP.PP.CD`

To align time windows, GDP per capita (PPP) is averaged over **2022–2024**.

After merging the datasets and dropping countries with missing GDP (PPP) data for that window, the final sample contains **128 countries**.

## What I did

- Data cleaning and merge (Pandas)
- Exploratory analysis of distributions (histogram/boxplot)
- Relationship inspection using scatterplots + LOWESS smoothing
- Comparison of:
    - Raw GDP per capita (PPP)
    - Log-transformed GDP per capita (PPP)
- Pearson correlation + bootstrap resampling for robustness
- Focused “zoom-in” on the **top 25% richest countries** to examine potential flattening at high income levels

## Key takeaways (high level)

- GDP per capita (PPP) and life satisfaction show a **strong positive association** across countries.
- The relationship appears **more linear in log(GDP)** than in raw GDP, consistent with **diminishing marginal returns** (proportional increases matter more than absolute increases).
- Among the richest countries, the relationship visually **flattens** and is sensitive to a small number of very high-income observations.

## Limitations

- Cross-sectional snapshot (not a long-run time-series test of Easterlin’s original claim about growth over time)
- Country-level averages hide within-country inequality
- Life satisfaction measures can be affected by survey wording, cultural response styles, and social desirability bias
- Very few ultra-high-income countries → limited evidence in the extreme right tail

## Reproducibility
### Option A: Run the notebook

Open:

- `notebooks/easterlin_paradox.ipynb`

### Option B: Install dependencies

```bash
python -m venv .venv
source .venv/bin/activate  # Windows: .venv\\Scripts\\activate
pip install -r requirements.txt
```
