# BME599_Final_Project

I employed flux balance analysis (FBA) to predict the impact of Alternative Oxidase (AOX) inhibition on central metabolism and energy flux in Schizosaccharomyces pombe using a genome-scale metabolic model (1,694 reactions, 1,546 metabolites).
Central Metabolism Impact:
- AOX activation (0-200 mmol/gDW/h) causes dose-dependent redistribution of electron transport chain flux
- Complex III flux decreases by 33% (372 → 249 mmol/gDW/h) at maximum AOX activity
- Complex IV flux compensates with 3-5% increase (532 → 550-557 mmol/gDW/h)

AOX Inhibition (SHAM Treatment):
- Dose-response analysis (0-100% inhibition) shows linear AOX flux reduction (45 → 0 mmol/gDW/h)
- Growth remains stable (63.79) indicating metabolic robustness through alternative pathways
- No IC50 reached, suggesting model compensates via Complex III/IV upregulation

Energy Flux Impact:
- AOX bypasses proton-pumping complexes (no H⁺ translocation)
- Maximum AOX capacity: 200 mmol/gDW/h under forced activation
- Represents energy-inefficient pathway (no oxidative phosphorylation coupling)

Classic Experiment (Antimycin A + SHAM):
- Combined Complex III inhibition + AOX blockage tested
- Model maintains growth through metabolic flexibility
- Validates S. pombe's known stress tolerance

Conclusion: FBA  predicts AOX's role as an electron overflow valve that redistributes central metabolic flux through the respiratory chain, with energy flux implications due to bypassing proton-pumping mechanisms.
