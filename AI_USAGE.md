# AI Usage

**Tool:** ChatGPT (OpenAI).

I used ChatGPT as a coding and analysis assistant while preparing this project, including help with Python implementation, explanations, figures, testing, and wording. Some notebook code and explanatory text were developed with AI assistance. The following are representative questions discussed during the work, paraphrased rather than verbatim quotes.

## Examples of assistance

**Q1 - neural spikes**

- "How can I organize the three firing models into separate Python functions, with clear parameters and a shared check for valid spike times?" Helped structure `regular_spikes`, `irregular_spikes`, `bursting_spikes`, and `validate_train`.
- "How do I draw a raster plot and comparable ISI histograms using Matplotlib?" Helped with `ax.vlines`, `np.diff`, plot labels, and common histogram bins.
- "Which statistics and small tests would help distinguish the models?" Helped implement firing rate, mean/median ISI, CV, interval checks, short-duration tests, and repeated Poisson simulations.

**Q2 - laptop data**

- "Which Pandas commands should I use to inspect missing values, duplicates, data types, and price ranges?" Helped organize the data audit.
- "How can I standardize OS categories and extract a storage type when a laptop has both SSD and HDD?" Helped develop and check the mappings.
- "Which plots would show RAM versus price and price differences between groups?" Helped with scatter plots, grouped summaries, boxplots, and readable labels.
- "How can I discuss outliers and phrase conclusions without confusing correlation with causation?" Helped with the IQR comparison and the scientific interpretation.

## Verification and critical checks

The notebooks include checks that run with the analysis: Q1 checks valid and ordered spike times, expected regular intervals, repeated Poisson behavior, bursting intervals, edge cases, and seeded reproducibility. Q2 checks numeric values, missing data, duplicates, category mappings, and mixed storage strings, then compares results with and without IQR-flagged prices. Both notebooks were also executed end-to-end during preparation on November 29, 2026.

For example, a basic text search for `SSD` would incorrectly treat combined `SSD + HDD` configurations as SSD-only, so the storage parsing was adjusted to keep mixed cases separate. Extreme laptop prices were also flagged for comparison rather than automatically deleted. These checks support the analysis but do not establish biological realism, causal price effects, or full representativeness of the dataset.
