# Pharmacovigilance & Adverse Event Signal Explorer (FDA FAERS)

An automated Python pharmacovigilance pipeline that queries real-world post-marketing surveillance data from the **FDA Adverse Event Reporting System (OpenFDA API)** to detect disproportionate adverse drug reaction (ADR) signals across targeted oncology therapies.

## Objectives
- Retrieve live adverse event report counts and MedDRA reaction terms for four targeted therapies: **Enzalutamide**, **Abiraterone**, **Sorafenib**, and **Lenvatinib**.
- Normalize raw report volumes into drug-specific reporting rates (%) to account for differential prescription and reporting frequency.
- Apply regulatory disproportionality screening (**Proportional Reporting Ratio [PRR]** and **one-sided Fisher’s exact test**) to isolate statistically significant drug–event signals.

## Methodology
1. **Data Acquisition (`requests`, `pandas`):** Programmatically queried the OpenFDA Drug Event endpoint for total report counts and top reported MedDRA Preferred Terms per agent.
2. **Disproportionality Analysis (`numpy`, `scipy.stats`):** Constructed $2 \times 2$ contingency tables comparing target drug–event frequencies against the comparator cohort.
3. **Signal Threshold Criteria (Evans Criteria):** Flagged positive safety signals where:
   - Case count ($a$) $\ge 3$
   - Proportional Reporting Ratio ($\text{PRR}$) $\ge 2.0$
   - Fisher’s exact test $p < 0.05$
4. **Interactive Visualization (`plotly`):** Generated comparative reporting rate bar charts and log-scaled PRR signal detection matrices exported as standalone HTML dashboards.

## Repository Structure
- `faers_signal_explorer.ipynb` — End-to-end Jupyter Notebook containing API extraction, statistical modeling, and interactive visualizations.
- `faers_reporting_rates.html` — Interactive grouped bar chart comparing ADR reporting rates across therapies.
- `faers_signal_matrix.html` — Interactive scatter matrix highlighting statistically significant disproportionality signals ($\text{PRR} \ge 2.0$).

## How to Run
```bash
pip install requests pandas numpy scipy plotly
jupyter notebook faers_signal_explorer.ipynb
