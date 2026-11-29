# Mini-Project 1: Neuroscience Data Analysis with Python

**Course project | Due: December 3, 2026**
Noa gez, 212751200

This repository contains the solutions to the two questions of Mini-Project 1: simulations of neuronal spike patterns and exploratory analysis of a laptop-price dataset.

## Files

- `Q1_neural_spikes.ipynb` - regular, irregular (Poisson), and bursting spike-train models over five seconds; raster plots, inter-spike interval summaries, validation, and repeated realizations.
- `Q2_laptop_analysis.ipynb` - data audit, operating-system normalization, storage-type extraction, three analytical investigations, outlier analysis, and a short scientific report.
- `laptop-price-dataset.csv` - original laptop data used by Q2.
- `figures/` - seven figures saved by the notebooks.
- `AI_USAGE.md` - brief record of AI assistance and verification.
- `requirements.txt` - Python packages needed to run the notebooks.

## Running the notebooks

Use Python 3.10 or later. In the project folder, install the dependencies:

```bash
python -m pip install -r requirements.txt
```

Open `Q1_neural_spikes.ipynb` and `Q2_laptop_analysis.ipynb` in Jupyter Notebook and run all cells from top to bottom. For example:

```bash
python -m jupyter notebook
```

Both notebooks use relative paths and save figures to `figures/`. Running Q2 reads the original CSV without modifying it. Fixed random seeds are used for reproducible examples and tests.

## Summary of approach

**Q1:** Three spike-time models represent periodic, Poisson-like, and clustered firing. The analysis compares timing, ISI distributions, firing rate, and ISI variability. Temporal, statistical, boundary-condition, and reproducibility checks assess whether the simulations match their stated assumptions.

**Q2:** Data checks precede cleaning and descriptive analyses. Operating-system labels are standardized, including a separately retained raw OS column, and mixed storage configurations are identified. RAM/price association, price differences across laptop types and storage categories, and the influence of IQR-flagged prices are examined. These descriptive associations do not establish causal relationships or necessarily represent the current laptop market.
