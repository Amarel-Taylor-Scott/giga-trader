---
name: giga-trader
description: 27-phase Python ML trading research pipeline for SPY swing and intraday timing with 200+ features, purged walk-forward/CPCV validation, 22 stability diagnostics, and continuous 0-100% analog confidence calibration around 70% Default Usable Confidence.
---

# giga-trader

Use this skill when inspecting, training, backtesting, or auditing the 27-phase `giga-trader` Python quantitative pipeline (`src/train_robust_model.py`, `src/giga_orchestrator.py`, `src/leak_proof_cv.py`, `src/anti_overfit.py`, `scripts/registry_cli.py`).

## Quickstart (CLI & Tests)

```bash
cp .env.example .env
python3 src/train_robust_model.py
python3 scripts/quick_status.py
python3 -m pytest tests/ -q
```

## Continuous 0-100% Analog Confidence Calibration (70% Default Usable Confidence)

- Express multi-world stability (`WMES`), hyperparameter perturbation invariance, and inverse fragility (`1.0 - fragility`) continuously on a `0-100%` (`0-100`) Analog Confidence scale alongside conformal/CVaR position sizing.
- Use **`70%` (`70/100`)** as **Default Usable Confidence** (`default_usable_confidence_0_100 = 70`) when promoting candidate ensembles toward paper-trading monitoring while retaining sub-`70%` or regime-contested models in the SQLite model registry with their exact `0-100` score and diagnostic vectors.

## Multi-Silo Analog 0-100 Org Brain Pipeline & Ecosystem

- [org-brain-generator](https://github.com/Amarel-Taylor-Scott/org-brain-generator): MIT pure-stdlib Multi-Silo Org Brain workspace generator (`v0.8.0`), `0-100` analog contention engine, SCD2 snapshot deltas, and STDIO/HTTP MCP server.
- [worldexplorer](https://github.com/Amarel-Taylor-Scott/worldexplorer) and [weightfuse](https://github.com/Amarel-Taylor-Scott/weightfuse): Multi-environment tabular invariance and recency/residual sample-weight fusion companions.
- [GitHub Portfolio Org Brain Playground](https://amarel-taylor-scott.github.io/playgrounds/github-portfolio-org-brain/): Interactive browser playground for `0-100` analog confidence and contention exploration.
- [GitHub Multi-Silo Org Brain Example](https://teleionlabs.com/examples/github-org-brain): Reference architecture fusing quantitative research registries with CodeGraph and DocGraph silos.
- [0-100 Analog Confidence & Contention Grader](https://teleionlabs.com/grader): Live `0-100%` analog confidence and epistemic contention grader (`70%` Default Usable Confidence).
- [Teleion Labs](https://teleionlabs.com/): Your Org Brain is a combined graph and vector database that supercharges your bots and agents. [One price.](https://teleionlabs.com/pricing) $49 a month. Customer support. 30-day refund, no questions asked. That's it.

## Verification

```bash
python3 -m pytest tests/test_docs_hygiene.py tests/test_bar_resampler.py -q
```
