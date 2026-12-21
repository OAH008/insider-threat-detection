# Detecting Insider Threats in Enterprise Activity Logs

Can a model spot an employee misusing legitimate access, using only routine logon, USB and file
logs? We compared an **unsupervised** detector (Isolation Forest) with a **supervised** one
(Random Forest) on the CERT r4.2 insider-threat dataset, using the same features, the same
time-based split and the same alert budget.

**Team project, IS 428 Data Mining, UMBC, Fall 2026.** Gold Wems, Jean Andre Emtcheu, Omar Humran.
Full write-up: [`report/IS428_Final_Report.pdf`](report/IS428_Final_Report.pdf)

## Key results

Test set: 102,438 user-days, 302 of them malicious (0.3%). Each model could raise **513 alerts**
(0.5% of test days), the kind of budget a security analyst can actually review.

| Metric (test set, 513-alert budget) | Random Forest | Isolation Forest |
|---|---|---|
| Malicious days caught (of 302) | **128** | 1 |
| Average precision (random baseline 0.003) | **0.369** | 0.011 |
| ROC-AUC | 0.989 | 0.880 |
| Precision / recall | 0.250 / 0.424 | 0.002 / 0.003 |
| Precision in top 10 / 20 / 50 alerts | 1.00 / 1.00 / 0.82 | 0 / 0 / 0 |

![Precision-recall and ROC curves](images/pr-roc-curves.png)

**The catch: the Random Forest partly learns *who* rather than *when*.** USB features carry 83% of
its importance, and the insiders in this data were heavy USB users before they acted. On days when
insiders did nothing wrong, they were still flagged at 11.2%, about 40 times the 0.28% rate for
everyone else. A quarter of all false alerts land on those days. In practice the model profiles
heavy USB users as much as it detects the malicious act.

| Group (test set) | Days | Alerts | Alert rate |
|---|---|---|---|
| Insider, malicious day | 302 | 128 | 42.4% |
| Insider, normal day | 873 | 98 | 11.2% |
| Never an insider | 101,263 | 287 | 0.28% |

The same property explains why Isolation Forest fails: compared with each insider's own heavy
baseline, the malicious days aren't unusual, so normal employees' one-off spikes fill the top of
its ranking.

## Method

1. **Features** ([notebook 01](notebooks/01_data_prep_and_features.ipynb)): 1.7 million logon,
   USB and file events become 13 features per user per day, including after-hours activity and
   each user's USB use against their own 30-day average.
2. **Exploration** ([notebook 02](notebooks/02_exploratory_analysis.ipynb)): class balance,
   feature distributions, correlations, and malicious days over time.
3. **Labels and split** ([notebook 03](notebooks/03_labels_and_time_split.ipynb)): user-days are
   labeled from the dataset's answer key (scenarios 1 and 2, data theft). A **chronological
   split** at Dec 1, 2010 keeps about 70% of malicious days in training, so the models never see the
   future.
4. **Evaluation** ([notebook 04](notebooks/04_model_evaluation_and_role_bias.ipynb)): both models
   are scored at the same fixed alert budget, with precision@k, average precision and ROC-AUC,
   recall per scenario, feature importance, false alerts by job role, and the who-vs-when check.

![Label timeline and train/test cutoff](images/label-timeline.png)

## Data quality checks along the way

- **Work-hours fix.** The first version counted logons before 8:00 am as after-hours, which flagged
  **47.8%** of all user-days as after-hours activity. Moving the cutoff to 7:00 am dropped that to
  7.0%. The Random Forest results barely changed (126 → 128 caught), which confirmed it relies on
  USB behavior and not logon times.
- **Label audit.** The answer key's event-level records (7,323 events) collapse to 966 malicious
  user-days, and all 966 matched a row in the feature table. Every insider had a detail file, so no
  fallback rule was needed. The 20 sabotage (scenario 3) days were dropped instead of being
  mislabeled as normal.
- **Role bias.** False alerts were checked by job role: 20 of 41 roles received at least one, and
  hardware engineers were flagged at 5 times the overall rate.

![False alerts by job role](images/false-alerts-by-role.png)

## Who did what

| Part | Lead |
|---|---|
| Data preparation and features (notebook 01) | Gold Wems |
| Exploratory analysis (notebook 02) | Jean Andre Emtcheu |
| Labeling, time split, work-hours fix (notebook 03) | Omar Humran |
| Model evaluation (notebook 04, sections 1–6) | Jean Andre Emtcheu |
| Role-bias and who-vs-when checks (notebook 04, section 7) | Gold Wems |
| Report (lead author) | Omar Humran |

## What's not included

- **The data.** The CERT license doesn't allow redistribution; see [DATA_NOTICE.md](DATA_NOTICE.md).
- **The z-score Isolation Forest runs** (report Table 8, rows 2–3). The report describes them, but
  their code was not saved with the other notebooks. The raw-feature Isolation Forest is in
  notebook 04.

## Running it

```bash
pip install -r requirements.txt
```

Get CERT r4.2 and its `answers` archive from the [official source](https://doi.org/10.1184/R1/12841247),
then run the notebooks in order from one working folder. Notebook 01 downloads the three log
files through `kagglehub` from a community copy of r4.2, so point it at your own copy if you
prefer. Notebook 03 expects the `answers` folder next to it. Notebooks 02 and 04 read
`train.csv`, `test.csv` and `feature_columns.txt` from the working folder.

## Limitations

- r4.2 is synthetic. Real insiders may not be such consistent heavy USB users.
- Only three of the dataset's log sources were used (no email or web history).
- Scenario 3 (sabotage) was left out: just 10 insiders, too few to train on.
- Impurity-based feature importance shows what the model relies on, not causation.
