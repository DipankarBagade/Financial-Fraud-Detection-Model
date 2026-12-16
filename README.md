# Fraud detection

![Which alerts matter? Plan a precision and recall test.](https://raw.githubusercontent.com/DipankarBagade/DipankarBagade/main/cards/16.svg)

**Project status** · Evaluation design only. The repository contains no trained model, transaction data or measured results.

## Proposed workflow

```mermaid
flowchart LR
    A["Labelled transactions"] --> B["Time-based split"] --> C["Score transactions"] --> D["Review alerts"]
```

## Which alerts deserve a reviewer's time?

A model can achieve high accuracy by labelling almost every transaction legitimate. I would compare models at a fixed daily review capacity and measure the fraud each one misses.

## Evaluation plan

1. Split labelled transactions chronologically. Reserve the latest period for a final test.
2. Build features from transaction amounts, frequency and prior account activity. Exclude information recorded after the decision.
3. Compare logistic regression, a decision tree and a random forest against a simple amount threshold.
4. Choose the alert threshold on validation data, then freeze it before measuring test performance.

| Decision | Measure | Question |
| --- | --- | --- |
| Allocate review capacity | Precision at K | Of the K highest-ranked alerts, how many are fraud? |
| Quantify missed risk | Recall | What fraction of confirmed fraud reaches review? |
| Estimate financial exposure | Missed fraud value | How much fraudulent transaction value falls below the threshold? |

## Evidence needed before deployment

A reproducible training script, a documented dataset, confusion matrices by time period and a comparison of false positives against the baseline. No performance claims are made until those artefacts are available.
