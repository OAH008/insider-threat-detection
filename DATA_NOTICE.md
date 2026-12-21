# Data notice

This project uses the **CERT Insider Threat Test Dataset, release r4.2**, published by the
CERT Division of the Software Engineering Institute, Carnegie Mellon University.

- Official source: https://doi.org/10.1184/R1/12841247
- The data is **synthetic**. It contains no real people or real employee activity.

**No data files are in this repository.** The dataset's end-user agreement does not allow it to be
redistributed online, so the raw logs, the answer key, and every table built from them row by row
(`daily_features.csv`, `labeled_daily.csv`, `train.csv`, `test.csv`) are kept out of the repo by
`.gitignore`. Notebook outputs that printed rows of the data have been cleared. What remains are
aggregate results: counts, metrics, and charts.

The report reproduces a few sample rows (Table 4), as the agreement allows for research papers, so:

> Copyright © 2011 ExactData, LLC, All Rights Reserved.

To rerun the notebooks, download r4.2 (and the `answers` archive) yourself from the official source
and accept its terms.
