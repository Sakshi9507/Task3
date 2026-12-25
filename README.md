# PageLeaf churn: model comparison

36 settings tried with 5-fold cross-validation (see `all_settings.csv`).

| Model | Precision | Recall | F1 | ROC-AUC |
|---|---|---|---|---|
| Logistic regression | 0.587 | 0.755 | 0.661 | 0.801 |
| Decision tree | 0.486 | 0.714 | 0.579 | 0.712 |
| Random forest | 0.550 | 0.673 | 0.606 | 0.776 |

## Which model should the retention team use?
I would use **logistic regression** (C=0.1, balanced class weight).

- It had the best cross-validation F1 (0.620) and ROC-AUC (0.777), so I did not choose it just from the test rows.
- On the test rows it caught 37 of 49 churners, more than the decision tree (35) and random forest (33).
- It raised 26 false alarms, so about 4 in 10 flagged customers would not have left. This is fine for a cheap action like an email or reminder, but not for an expensive discount.
- It is also the easiest of the three to explain.

A retention team cares about recall because a missed churner is a lost customer. Balanced class weight helps with this, since only about 31% of customers churn.

**Limits:** the test set is small (160 rows), so the numbers could change with another split. The probabilities are shifted by class weighting and should be used to rank customers, not read as exact chances.
