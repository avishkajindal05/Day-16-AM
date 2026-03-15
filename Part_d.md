# Part D --- AI‑Augmented Task

## Prompt Given to AI

Explain Type I and Type II errors in the context of a fraud detection
system. What are the real‑world consequences of each, and how do you
balance them?

## AI Output

Type I error occurs when a legitimate transaction is incorrectly flagged
as fraud.\
This causes inconvenience to customers, declined purchases, and
potential loss of trust.

Type II error occurs when fraudulent activity is not detected.\
This leads to financial losses, chargebacks, and security risks for the
business.

Balancing these errors involves adjusting detection thresholds.
Increasing sensitivity reduces missed fraud but increases false alarms.

## Evaluation

The explanation is correct.

In machine learning terms:

Type I error ≈ False Positive\
Type II error ≈ False Negative

These relate directly to the **precision‑recall tradeoff**:

-   Higher recall → fewer Type II errors
-   Higher precision → fewer Type I errors

Fraud detection systems usually prioritize reducing Type II errors while
keeping Type I errors at an acceptable level.
