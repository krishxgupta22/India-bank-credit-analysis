# Bank Credit Sector Growth Monitor

**Which sectors are driving India’s bank credit growth, and which should a credit committee review first?**

An MBA Finance analytics project using Reserve Bank of India data, Python and Google Colab.

[Open the notebook in Google Colab](https://colab.research.google.com/drive/1PMUYGP-DJiY6WYyHZVMqmavJNwJfSRIZ?usp=sharing) · [Presentation](presentation/credit_committee_presentation.pdf) · [Research brief](reports/research_brief.docx) · [NotebookLM notebook](https://notebooklm.google.com/notebook/08f5afdb-7e59-4664-972c-3c378aa9f78e)

## Key findings (31 May 2026, against May 2025)

Non-food credit stood at ₹213.8 lakh crore, up 17.4%.

| Sector | Outstanding (₹ lakh crore) | Growth | Share of four-sector credit |
|---|---:|---:|---:|
| Personal loans | 70.15 | 15.4% | 34.5% |
| Services | 60.45 | 20.4% | 29.7% |
| Industry | 46.24 | 17.5% | 22.7% |
| Agriculture and allied | 26.41 | 14.9% | 13.0% |

- **Largest is not fastest.** Personal loans are the biggest book, while services grew fastest and added the most credit (₹10.25 lakh crore).
- **NBFC lending matters.** It grew 33.7% and accounts for 51% of the rise in services credit. Without it, services grew 14.4%.
- **Gold loans rose 105.5%.** RBI notes that one bank reclassified some farm loans into this category from May 2024. Both comparison dates fall after that change, so it does not by itself explain the rise.
- **Uneven sub-sectors.** Micro and small industry grew 26.2% and credit cards 1.3%, while consumer durables fell 2.6%.

## Charts

![Notebook chart](images/chart_01.png)

![Notebook chart](images/chart_03.png)

![Notebook chart](images/chart_08.png)

## Recommended review order

1. NBFC exposure and concentration limits
2. Gold-loan growth and collateral quality
3. Secured and unsecured mix within personal loans

## Method

Data loading, quality checks, cleaning, exploratory analysis, visualisation and verification. Recalculated growth rates for total non-food credit and the four sectors are within 0.05 percentage points of RBI’s reported figures.

## Repository structure

```
data/           dataset and source notes
notebooks/      Python analysis
images/         charts from the notebook
presentation/   7-page presentation
reports/        research brief
```

## Run it

1. Put the CSV in `data/`.
2. `pip install -r requirements.txt`
3. `jupyter notebook notebooks/credit_monitor_analysis.ipynb`

In Colab, upload the CSV to the Files pane, then run all cells.

## Limitations

- Figures are provisional and describe the banking system, not any one bank’s loan book.
- Sector data covers about 95% of non-food credit.
- Year-on-year growth is available for May 2026 only.
- Credit balances say nothing about defaults, NPAs or profitability.

## Tools

Python (pandas, NumPy, Matplotlib, Seaborn), Google Colab, Google Docs, NotebookLM, Perplexity, Gemini, Excel.
