# Attribution and Prior Art

`giga-trader` builds on established quantitative finance, statistical feature selection, and distribution-free risk-sizing literature (implemented in Python atop `numpy`, `pandas`, `scipy`, `scikit-learn`, `xgboost`, `lightgbm`, and `statsmodels`; no third-party library source code is vendored):

1. **Information Bars, Triple-Barrier Labeling, Meta-Labeling & Purged/CPCV Cross-Validation**: Marcos Lopez de Prado, *Advances in Financial Machine Learning*, Wiley (2018).
2. **Microstructure & Illiquidity Signals**: David Easley, Marcos Lopez de Prado, and Maureen O'Hara, *"Flow Toxicity and Liquidity in a High-Frequency World"* (VPIN, Review of Financial Studies, 2012); Yakov Amihud, *"Illiquidity and stock returns"*, Journal of Financial Markets (2002).
3. **Stability Selection, Knockoffs & Rashomon Sets**: Nicolai Meinshausen and Peter Buhlmann, *"Stability Selection"*, JRSS-B (2010); Rina Foygel Barber and Emmanuel J. Candes, *"Controlling the false discovery rate via knockoffs"*, Annals of Statistics (2015); Leo Breiman, *"Statistical Modeling: The Two Cultures"* (Rashomon multiplicity, Statistical Science, 2001).
4. **Conformal Prediction & CVaR Risk Sizing**: Vladimir Vovk, Alex Gammerman, and Glenn Shafer, *Algorithmic Learning in a Random World*, Springer (2005); R. Tyrrell Rockafellar and Stanislav Uryasev, *"Optimization of Conditional Value-at-Risk"*, Journal of Risk (2000).

## Related Open-Core & Hosted Ecosystem

- [org-brain-generator](https://github.com/Amarel-Taylor-Scott/org-brain-generator) (MIT): Multi-Silo Org Brain generator with continuous `0-100%` analog confidence calibration (`70%` Default Usable Confidence), SCD2 snapshot deltas, and MCP server.
- [worldexplorer](https://github.com/Amarel-Taylor-Scott/worldexplorer) and [weightfuse](https://github.com/Amarel-Taylor-Scott/weightfuse) (MIT): Multi-environment tabular invariance and recency/residual sample-weight fusion.
- [0-100 Analog Confidence & Contention Grader](https://teleionlabs.com/grader) and [Vault Plans](https://teleionlabs.com/pricing): Continuous `0-100%` confidence/contention grading and Free Sandbox + Pro/Team/Agency Multi-Silo Org Brain vaults.
