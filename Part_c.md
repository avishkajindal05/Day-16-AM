# Part C --- Interview Ready

## Q1 --- p‑value vs Confidence Interval

A p‑value measures the probability of observing results at least as
extreme as the data assuming the null hypothesis is true. It is
primarily used for hypothesis testing.

A confidence interval provides a range of plausible values for the true
population parameter.

Key difference: - p‑value answers: *Is there evidence of an effect?* -
confidence interval answers: *How large might the effect be?*

Confidence intervals are more informative for decision‑making because
they show the magnitude and uncertainty of an effect.

## Q2 --- Coding Implementation

``` python
import numpy as np
from scipy import stats

def ab_test(control, treatment, alpha=0.05):

    normal_control = stats.shapiro(control).pvalue > 0.05
    normal_treat = stats.shapiro(treatment).pvalue > 0.05

    if normal_control and normal_treat:
        stat, p = stats.ttest_ind(treatment, control)
    else:
        stat, p = stats.mannwhitneyu(treatment, control)

    diff = np.mean(treatment) - np.mean(control)

    pooled_std = np.sqrt((np.var(treatment)+np.var(control))/2)
    effect_size = diff / pooled_std

    se = np.sqrt(np.var(treatment)/len(treatment) + np.var(control)/len(control))
    ci = (diff - 1.96*se, diff + 1.96*se)

    return {
        "statistic": stat,
        "p_value": p,
        "reject_H0": p < alpha,
        "effect_size": effect_size,
        "ci_95": ci
    }
```

## Q3 --- Questions Before Shipping

1.  Is the effect large enough to create meaningful business impact
    despite statistical significance?
2.  Did the experiment run long enough and include enough users to
    ensure the result is stable?
3.  Are there any negative side effects (conversion drop, churn
    increase, UX issues)?
