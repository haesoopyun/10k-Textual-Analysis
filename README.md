# Textual Analysis of SEC 10-K Filings: Risk, Uncertainty, and Disclosure Strategy in Tesla and Ford (2013–2022)

An end-to-end NLP pipeline that parses SEC 10-K filings, extracts Item 1A (Risk Factors) and Item 7 (MD&A), computes Loughran–McDonald sentiment and Gunning Fog readability metrics, and links them to market and accounting data to examine how disclosure language shifts across the Covid regime.

## Research Questions

1. Do risk and uncertainty language intensify during the Covid regime (2019-2021)?
2. Do Tesla (growth/innovation) and Ford (mature/industrial) differ in their disclosure sensitivity to regime changes?
3. Does risk language intensity co-move with realised equity volatility?

## Key Findings

The Covid regime produced measurable but heterogeneous shifts in disclosure language. Ford's RiskRatio declined during the pandemic (diluted by expanded boilerplate), whilst Tesla's trajectory diverged. The negative pooled association between risk disclosure intensity and volatility reflects a Simpson's paradox: Ford produces denser risk language but lower volatility, whilst Tesla discloses less risk vocabulary yet experiences substantially higher realised volatility.

<p align="center">
  <img src="figures/fig1_risk_ratio_item1a.png" width="48%" />
  <img src="figures/fig2_unc_ratio_item1a.png" width="48%" />
</p>

<p align="center">
  <img src="figures/fig3_net_tone_mda.png" width="48%" />
  <img src="figures/fig4_fog_mda.png" width="48%" />
</p>

<p align="center">
  <img src="figures/fig5_regime_means_bar.png" width="55%" />
  <img src="figures/fig6_scatter_risk_vol.png" width="43%" />
</p>

## Repository Structure

```
├── notebooks/
│   ├── 01_download_10k.ipynb       # Download 10-K HTML filings from SEC EDGAR
│   ├── 02_extraction_10k.ipynb     # Extract Item 1A and Item 7 (MD&A) sections
│   ├── 03_LM_Dictionary.ipynb      # Build LM word lists (neg, pos, uncertainty, risk)
│   ├── 04_Textual_Metrics.ipynb    # Compute sentiment ratios, Fog index → text_panel.csv
│   ├── 05_Financial_Panel.ipynb    # Compute volatility, leverage, ROA → financial_panel.csv
│   ├── 06_Merge_Visualisation.ipynb # Merge panels, generate all figures
│   └── 07_Regressions.ipynb        # Pooled OLS regressions (3 specifications)
├── data/
│   ├── raw_filings/                # 10-K HTML files (TSLA/, F/) and CRSP/Compustat extracts
│   ├── clean_sections/             # Extracted plain-text sections (item1a, mda)
│   ├── dictionaries/lm/            # Loughran–McDonald word lists
│   ├── features/                   # text_panel.csv, merged_panel.csv
│   └── financial/                  # financial_panel.csv
├── figures/                        # Publication-quality figures (300 DPI)
├── requirements.txt
├── LICENSE
└── README.md
```

## Methodology

### Textual Measures (per section, per firm, per year)

| Measure | Formula |
|---------|---------|
| **RiskRatio** | constraining words / total words (LM Constraining as risk proxy) |
| **UncertaintyRatio** | uncertainty words / total words |
| **NetTone** | (positive words − negative words) / total words |
| **Fog Index** | 0.4 × (words/sentences + 100 × complex words/words) |

### Financial Measures

| Variable | Source |
|----------|--------|
| **Annualised volatility** | sd(daily returns) × √252 from CRSP daily prices |
| **Leverage** | (dlc + dltt) / at from Compustat |
| **ROA** | ni / at from Compustat |

### Regression Specification (pooled OLS, n = 20)

```
σ(t,i) = α + β·TextualMeasure(t,i) + γ·Leverage(t,i) + δ·ROA(t,i) + η·Covid(t) + ε(t,i)
```

Three model variants: (1) RiskRatio only, (2) UncertaintyRatio only, (3) both. The best-performing specification (Model 3) yields an adjusted R² of 0.771. All analysis is descriptive; findings are interpreted as co-movement rather than causal inference.

## Data Sources

- **10-K filings:** SEC EDGAR (Tesla Inc, Ford Motor Co, fiscal years 2013-2022)
- **Daily prices:** CRSP/Compustat Merged daily via WRDS
- **Annual fundamentals:** Compustat North America Fundamentals Annual via WRDS
- **Dictionaries:** Loughran–McDonald Master Dictionary (2024 vintage)

## References

- Loughran, T. & McDonald, B. (2011). When is a liability not a liability? Textual analysis, dictionaries, and 10-Ks. *Journal of Finance*, 66(1), 35–65.
- Campbell, J. L. et al. (2014). The information content of mandatory risk factor disclosures in corporate filings. *Review of Accounting Studies*, 19(1), 396–455.
- Bodnaruk, A., Loughran, T. & McDonald, B. (2015). Using 10-K text to gauge financial constraints. *Journal of Financial and Quantitative Analysis*, 50(4), 623–646.
- Avramov, D., Cheng, S. & Metzker, L. (2023). Machine learning vs. economic restrictions: Evidence from stock return predictability. *Management Science*, 69(5), 2587–2619.
- Loughran, T. & McDonald, B. (2023). Management disclosure of risk factors and COVID-19. *Financial Innovation*, 9, 53.

## Licence

[MIT](LICENSE)
