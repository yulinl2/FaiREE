# FaiREE: fair classification with finite-sample and distribution-free guarantee
Puheng Li, James Zou, and Linjun Zhang
https://arxiv.org/abs/2211.15072

> ⚠️ This is the **original FaiREE flat-script reference** (ICLR 2023). The
> active FaiREE-with-missing-data extension lives in sister repo
> [`yulinl2/fairee-experiment`](https://github.com/yulinl2/fairee-experiment)
> on branch `claude/recover-dev-intent-eQY0u`. See
> [TLDR.md](https://github.com/yulinl2/fairee-experiment/blob/claude/recover-dev-intent-eQY0u/TLDR.md)
> for the 90-second overview, the
> [decision board](https://yulinl2.github.io/fairee-board/) for the
> work-item state, and
> [GLOSSARY.md](https://github.com/yulinl2/fairee-experiment/blob/claude/recover-dev-intent-eQY0u/GLOSSARY.md)
> if you need to decode acronyms.


For FaiREE with Equality of Opportunity, run FaiREE_EOO.py
For FaiREE with Equalized Odds, first run gen.py and then FaiREE_EO.py

Prerequisites: python 3.7+

We've included several baselines from the following papers:
(FairBayes): Bayes-optimal classifiers under group fairness.
(ROC): Decision theory for discrimination-aware classification.
(Eq): Equality of opportunity in supervised learning.
(CEq): On fairness and calibration.
(Meta-cl): Classification with fairness constraints: A meta-algorithm with provable guarantees.
(Adv-debias): Mitigating unwanted biases with adversarial learning.
(LAFTR): Learning adversarially fair and transferable representations.
(Fairdecision): Fair decisions despite imperfect predictions.
