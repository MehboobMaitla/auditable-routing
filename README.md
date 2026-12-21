# Who Should the Model Listen To?

**Auditable routing when one input source is damaged**

A small study motivated by Hooman, Wu, Larson and Gupta, [*Multimodal Routing for Interpretable, Robust, and Auditable Clinical Prediction*](https://arxiv.org/abs/2607.09982). That work studies routing across clinical notes, chest X-rays and longitudinal data, including simulated missing modalities. This independent project asks a narrower question on a tiny dataset: what if an input is present but corrupted? It does not reproduce their method.

## Method

- **Data:** the Wisconsin Diagnostic Breast Cancer dataset bundled with scikit-learn.
- **Pseudo-modalities:** its mean, standard error and worst-value feature groups, each with its own logistic regression expert. These are not true modalities.
- **Router:** an expert's weight shrinks when its input looks unusually large compared with training data. The weights are stored, so each prediction can be audited.
- **Baselines:** early fusion (one model on all features) and late averaging of experts.
- **Damage:** one group at test time is removed, given added noise, or shifted by a gain error. Missing inputs are assumed known to the router.
- 50 stratified 70/30 splits, with each group damaged in turn.

## Results

Balanced accuracy (%):

| Condition | Early fusion | Late average | Routed |
|---|---|---|---|
| clean | 97.0 | 95.1 | 94.9 |
| missing | 93.3 | 92.8 | 93.9 |
| noise 1 | 94.1 | 93.5 | 93.2 |
| noise 3 | 83.6 | 91.6 | 93.7 |
| gain 0.5 | 94.9 | 95.1 | 94.5 |
| gain 2 | 84.1 | 93.7 | 93.6 |

## Findings

1. **Routing has a cost on clean data**: 94.9% against 97.0% for early fusion.
2. **It helps most under heavy noise**: 93.7% against 83.6% for early fusion.
3. **Separate experts explain much of the robustness.** Under large gain error, simple averaging does as well as routing.
4. **Mild damage goes largely unnoticed.** At noise 1, the damaged group keeps a weight of 0.32, close to an equal share of 0.33. At noise 3 it falls to about 0.05.
5. **Metrics can disagree.** At gain 2, the routed model has lower AUROC (97.3) than the other two (98.8), so no method wins everywhere.

## Impact

A logged routing weight gives a simple record of which source a prediction relied on. It can flag severe input faults, but should not be trusted to catch subtle ones.

## Limitations

- A small, clean, tabular dataset with highly correlated feature groups. Nothing here supports clinical use.
- The faults are artificial and affect every test sample.
- The router's rule and temperature were chosen by hand and only detects unusually large values.
- A routing weight shows reliance, not a causal explanation.

## Next steps

Learn the reliability score, test on real multimodal data with natural missingness, and check whether routing behaves differently across patient subgroups.

## Run it

Open `auditable_routing_under_failure.ipynb` in Google Colab and choose **Runtime → Run all**. It needs NumPy, pandas, scikit-learn and Matplotlib.

## Author

Mehboob Ahmad · [GitHub](https://github.com/MehboobMaitla) · [LinkedIn](https://www.linkedin.com/in/mehboobmaitla/)
