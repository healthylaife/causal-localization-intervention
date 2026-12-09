# Localizing and Mitigating Counterfactual Bias in Medical LLMs through Causal Mediation Analysis (CMA).

In this study, we propose a causal analysis method to quantify the degree and origins of such inconsistency. Specifically, we use single-token attribute substitution as a perturbation and use causal mediation analysis to estimate an attribute's effect on the clinical responses that pass through each head inside LLMs. This procedure can localize the observed diverging behavior to a small set of model heads. We also present ways to intervene on the localized heads at inference time to mitigate observed inconsistencies. Through an extensive series of experiments, we demonstrate the effectiveness of our method in (i) localizing the key parts of LLMs responsible for divergence and  (ii) mitigating the divergence using the proposed interventions.


<div align="center">
  <img src="figs/flowdiagram.png" alt="Pipeline">
  <p><em>Figure 1: Pipeline flow diagram</em></p>
</div>
