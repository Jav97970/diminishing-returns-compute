# Diminishing Returns: Is More Compute Still Worth It?

An economic analysis of compute efficiency in AI model development, asking whether the massive increases in training compute are generating proportional returns — or whether we've entered a regime of diminishing returns.

## Key Findings

- **The cost to train a frontier model went from ~$10,000 (2017) to ~$279 million (2025).** That's roughly exponential, with costs increasing by an order of magnitude every two years.

- **Academic impact per unit of compute has collapsed.** Citations per year per FLOP dropped by roughly 50,000x between 2018 and 2024. Each additional FLOP generates dramatically less academic impact than it did a few years ago.

- **Compute doesn't cleanly separate frontier from non-frontier models.** In several years, non-frontier models used as much compute as frontier ones. Spending more doesn't guarantee you reach the frontier.

- **Training is getting more compute-intensive, not less.** FLOP per parameter has increased ~3,700x since 2017. We're not training smarter — we're training harder.

## Why This Matters

Diminishing returns don't democratize AI. They make concentration worse, because only the wealthiest organizations can keep playing a game where each round costs ten times more than the last. This is an allocation question as much as an access question — and one that economists and policymakers should be paying more attention to.

## Data

Source: [Epoch AI — Notable AI Models](https://epoch.ai/data/ai-models) (Creative Commons Attribution 4.0)

The snapshot used here was downloaded in May 2026. All 2026 figures reflect data through April 24, 2026 only. Training costs are reported in 2023 USD.

## Repository Structure

```
├── diminishing_returns.ipynb    # Full analysis with code and visualizations
├── notable_ai_models.csv        # Epoch AI dataset (May 2026 snapshot)
└── README.md
```

## Running the Analysis

Clone the repo and run the notebook:

```bash
git clone https://github.com/Jav97970/diminishing-returns-compute.git
cd diminishing-returns-compute
jupyter notebook diminishing_returns.ipynb
```

Or upload `diminishing_returns.ipynb` and `notable_ai_models.csv` to [Google Colab](https://colab.research.google.com/) and run all cells.

Requirements: Python 3.8+, pandas, matplotlib, numpy, scipy.

## Related Work

This is the second analysis in a series on AI industry concentration. See also: [The Shrinking Club: Who's Been Pushed Out of Frontier AI Development?](https://github.com/Jav97970/ai-frontier-concentration)

## Citation

```
Epoch AI, "Data on AI Models." Published online at epoch.ai.
Retrieved from https://epoch.ai/data/ai-models. CC-BY 4.0.
```

## License

Analysis code: MIT License. Data: [CC-BY 4.0](https://creativecommons.org/licenses/by/4.0/) (Epoch AI).
