---
title: "PHASECAST / MURO: A Support-Conditioned Probabilistic Retrieval Architecture for Cross-Pass Resident Space Object Photometric Forecasting"
subtitle: "Technical Research Disclosure - Version 1.0"
author: "Alejandro Natanael Muro Rubio"
date: "2026-08-10"
lang: en-US
subject: "PHASECAST / MURO technical research disclosure; ORCID 0009-0006-4652-6165"
keywords:
  - resident space objects
  - space domain awareness
  - photometric light curves
  - probabilistic forecasting
  - Transformers
  - uncertainty quantification
  - support-conditioned mixture
  - MURO
  - PHASECAST
geometry: margin=24mm
fontsize: 10.5pt
colorlinks: true
linkcolor: MidnightBlue
urlcolor: MidnightBlue
---

\begin{center}
\textbf{Alejandro Natanael Muro Rubio}\\
Universidad Autónoma de Nayarit\\
Licenciado en Matemáticas\\
ORCID 0009-0006-4652-6165\\[1em]
Zenodo DOI: 10.5281/zenodo.21869975\\
Restricted archive DOI: 10.5281/zenodo.21870059\\
Public priority record: https://github.com/alejandromuro2000-wq/PHASECAST-MURO\\[1em]
Copyright © 2026 Alejandro Natanael Muro Rubio. All rights reserved.
\end{center}

\vfill

> **Research status.** This disclosure reports frozen development evidence. The independent MMT final-test procedure terminated for a preregistered technical reason and did not produce a valid confirmatory result. No global state-of-the-art or operational-validation claim is made.

\newpage

# Abstract

Resident space object (RSO) photometry records brightness as a function of time during a short observation pass. The scientific question addressed here is whether several earlier passes can support a calibrated probabilistic forecast of the phase-invariant photometric signature of a future independent pass. PHASECAST formulates this as conditional density estimation rather than classification or point prediction. Its selected architecture, the Multi-pass Uncertainty-aware Retrieval Operator (MURO), applies shared expert parameters separately to support observations, producing support-indexed predictive hypotheses conditioned on the future query context. A learned, group-specific, query-blind router weights those support hypotheses together with a query-conditioned global component, and the resulting Gaussian components are retained as an exact dimensionwise predictive mixture. Three independently trained and calibrated models form an outer equal-weight E3 mixture without moment matching.

Under the frozen development protocol, MURO-E3 obtained object-macro CRPS 0.4800, compared with 0.4981 for PHASECAST-F1, a relative improvement of 3.63%; approximately 91.17% of development objects improved. Registered mechanism interventions indicated that preserving the explicit support-level mixture was essential under the frozen gate, while learned retrieval and the global expert were contributory. Within the scoped primary-source literature reviewed through 2026-08-10, no direct architectural match was identified for the complete combination of observation-indexed support distributions, learned support routing, a global component, and exact output mixing for future independent-pass RSO forecasting. This is a scoped distinctive-combination conclusion, not a claim that the individual primitives are new. Evidence remains development-based, the controlled contemporary benchmark is post-hoc and incomplete, and the independent MMT final test was technically inconclusive. No global state-of-the-art claim is made.

# 1. Motivation and space-domain-awareness context

Optical monitoring can provide photometric sequences for objects in Earth orbit. Those sequences reflect a mixture of illumination, viewing geometry, object structure, rotational behavior, material response, sensor characteristics, atmosphere, and sampling. A short observed light curve is therefore informative but not uniquely invertible: it does not by itself determine shape, attitude, material, or a coupled physical state. PHASECAST deliberately avoids such inverse claims. Its narrower target is predictive: given several historical passes and the timing or sampling context of a planned query, estimate a probability distribution over a future phase-invariant signature.

Cross-pass forecasting differs from interpolation within one observed curve. The target pass is independent and occurs later. Its absolute rotational phase is unavailable, and the object may exhibit changes not explained by the available history. A useful forecast should preserve multiple hypotheses when the historical supports disagree, expose calibrated uncertainty, and retain a global fallback when no individual support is reliable.

The methodological motivation is consequently probabilistic. A point prediction can average incompatible hypotheses into an implausible center. A single Gaussian can also erase multimodality. The project therefore scores predictive distributions using the continuous ranked probability score (CRPS), negative log likelihood, coverage and width, calibration summaries, structural checks, and object-level inference. Accuracy and classification F1-score are not the governing metrics because the target is continuous and probabilistic.

![PHASECAST contribution hierarchy. The task, operator, evidence, and limits are kept separate.](../../results/novelty/figures/NFIG06_CONTRIBUTION_HIERARCHY.pdf){ width=82% }

\newpage

# 2. Cross-pass RSO photometric forecasting problem

Let an object have a set of historical supports $H=\{s_j\}_{j=1}^{K}$, where each support summarizes one earlier pass and $3\leq K\leq8$. Let $q$ represent future-query timing and sampling context available before the future photometry is observed. The target is a vector $y\in\mathbb{R}^{39}$ of primitive phase-invariant descriptors. The predictive task is

$$p(y\mid H,q).$$

The primary development split is object-disjoint: object identities in the development population are not used for training. Identifiers support governance, grouping, and split integrity only; they are never model features. A separate longitudinal population was designed for future blocks of known objects. The independent final-test procedure was opened once under a frozen protocol, but a required stress stratum contained no eligible objects. The hard stop was obeyed, so the final scientific gates were not evaluated.

This distinction matters. Development evidence supports architecture study and scoped comparison within the available source. It does not establish sensor transfer, operational deployment, external generalization, or independent final confirmation.

# 3. PHASECAST task and 39-D phase-invariant signature

The primitive target contains three semantically distinct groups:

| Group | Dimensions | Purpose |
|:--|--:|:--|
| LEVEL | 1 | normalized level descriptor |
| SHAPE | 6 | centered quantile or morphology descriptors |
| SPECTRAL | 32 | frequency-domain magnitude descriptors |

Amplitude is derived from centered upper and lower quantiles rather than represented by a redundant independent head. The signature is phase-invariant by construction within the declared transformation, but it is not a unique raw future light curve. Many time-domain curves can share the same signature. The output therefore cannot be interpreted as a physical reconstruction or as unique evidence of attitude, shape, or material.

Every transform used for scientific modeling was frozen from training-side information. Normalization and frequency construction excluded final-test information. Statistical inference aggregates episodes within object and then weights objects uniformly, preventing objects with many episodes from dominating the reported score.

# 4. MURO architecture

MURO is a query-blind support-routing, support-conditioned probabilistic-mixture architecture for cross-pass forecasting. Its compact description is a support-conditioned probabilistic retrieval architecture. The word support identifies one historical pass encoded as a frozen 66-dimensional token. A support-conditioned expert is not a separately parameterized network: one shared expert network is applied independently to each support and the encoded query.

The frozen M02 model receives supports of shape $[B,8,66]$, a support mask $[B,8]$, query context $[B,33]$, and target $[B,39]$. Support and query encoders map their inputs to width 192. Three output families use separate routers and expert heads for LEVEL, SHAPE, and SPECTRAL components. The frozen single-model parameter count is 1,028,130.

![MURO mechanism summary. Supports instantiate predictive components through shared expert parameters.](../../results/sota_final/figures/F10_MURO_MECHANISM_SUMMARY.pdf){ width=94% }

\newpage

# 5. Mathematical formulation

Support and query encodings are

$$h_j=E_s(s_j),\qquad u=E_q(q).$$

For group $g$, let $t_g$ be a learned group token. The frozen M02 router produces

$$a_{jg}=R_{s,g}(h_j+t_g),\qquad a_{0g}=R_{0,g}(t_g),$$

$$\pi_g=\operatorname{softmax}_{\text{masked}}(a_{0g},a_{1g},\ldots,a_{Kg}).$$

The router never receives $u$, hence it is query-blind. Invalid supports receive zero numerical probability after masking. The overall prediction is not query-blind: each support expert receives both the support encoding and the query encoding,

$$(\mu_{jg},\log\sigma_{jg})=F_g([h_j,u]),$$

while the global expert is query-conditioned,

$$(\mu_{0g},\log\sigma_{0g})=F_{0g}(u).$$

Scale is bounded through

$$\log\sigma=-5+8\operatorname{sigmoid}(r),$$

and a frozen positive calibration factor $\alpha_r$ multiplies each scale. For dimension $d$ in output group $g(d)$,

$$p_r(y_d\mid H,q)=\sum_{j=0}^{K}\pi_{j,g(d)}\,\mathcal{N}\!\left(y_d;\mu_{j,d},(\alpha_r\sigma_{j,d})^2\right).$$

Weights are shared across dimensions within each group. Evaluation uses dimensionwise marginal mixtures under a factorized scoring convention,

$$p_r(y\mid H,q)=\prod_{d=1}^{39}p_r(y_d\mid H,q).$$

This expression does not define a coupled 39-dimensional joint distribution.

# 6. Support-conditioned experts

Each valid historical support instantiates one predictive component through the same expert parameters. Support identity remains explicit at the predictive-distribution layer. This differs from pipelines that aggregate all context representations before decoding a single output density. It also differs from a conventional mixture of separately parameterized expert subnetworks: MURO shares the support-expert parameters and changes their conditioning input.

The construction provides an interpretable computational role for history without treating router weights as causal explanations. The registered interventions support only the bounded phrase *mechanistically probed support relevance*. A high routing weight means the frozen model assigned more mixture mass to one support component for an output group; it does not identify a physical cause.

# 7. Query-blind routing and query-conditioned prediction

The distinction between routing and prediction is central. M02 routing depends on encoded supports and group tokens but not on the future query encoding. Expert prediction, including every support expert and the global expert, does depend on the query. Consequently, “query-blind router” is accurate, while “query-blind prediction” is not.

Registered ablations found family-specific output routing weak or redundant and explicit query-conditioned routing weak or redundant under the frozen inner-validation gate. The selected M02 formulation therefore retains group-specific support routing while removing query input from the router. This simplification was made before the one-shot development evaluation.

\newpage

# 8. Exact predictive mixture

The model retains component means, scales, and weights through likelihood, CRPS, and quantile computation. It does not replace the mixture with a moment-matched Gaussian. Exact retention matters when historical supports imply competing hypotheses: moment matching can place probability mass between components and alter tail behavior.

![Two mixture levels. Within-model support/global components and across-seed components remain distinct.](../../results/novelty/figures/NFIG04_TWO_LEVEL_MIXTURE.pdf){ width=90% }

# 9. Global expert

Component zero is a query-conditioned global expert. It provides a learned predictive prior when no historical support is sufficiently informative. Removing the global expert degraded the registered inner-validation score, so it is classified as contributory rather than ornamental. The global expert is not claimed to be new in isolation.

# 10. E3 deployment

Three independently trained and calibrated seeds are combined as an equal mixture:

$$p_{E3}(y_d\mid H,q)=\frac{1}{3}\sum_{r=1}^{3}p_r(y_d\mid H,q).$$

This outer mixture preserves every seed-by-support component. It is separate from the within-model support mixture and is not moment matched. The E3 construction was frozen before the one-shot development evaluation.

# 11. Experimental methodology summary

The study developed through governed stages: data audit and object-disjoint splitting; statistical and neural baselines; evaluation of a hierarchical raw-point Transformer; selection of a signature-level Perceiver model designated F1; train-only internal development of MURO; registered mechanism ablations; one-shot official development evaluation; metric reconciliation; and a later post-hoc controlled contemporary comparison.

Training, tuning, calibration, and development populations were separated. Architecture selection used a train-derived inner split. The official development population was opened for MURO only after model states, calibration, metrics, gates, and comparators were frozen. Object-level paired bootstrap inference used objects as resampling units. Negative and null outcomes were retained.

The final MMT evaluation did not complete validly. A preregistered high-irregularity stress stratum had zero eligible objects against the required minimum of 50. No threshold was reduced and no rescue evaluation was run. The test remains consumed and scientifically non-confirmatory.

\newpage

# 12. Main development results

The primary frozen development comparison is:

| Model | Object-macro CRPS | Status |
|:--|--:|:--|
| MURO-E3 | 0.48000191761829913 | development-validated |
| PHASECAST-F1 | 0.49809022889330395 | development-validated |

MURO’s relative CRPS improvement over F1 was 3.6315330488%. Approximately 91.1675126904% of development objects improved. The paired object-bootstrap interval for the MURO-minus-F1 CRPS difference was $[-0.019409448957414317,-0.01677985655018284]$.

These values describe development evaluation, not accuracy and not independent final-test confirmation. Lower CRPS indicates a better probabilistic forecast under the frozen scoring rule.

![Frozen development comparison. Lower CRPS is better.](../../results/sota_final/figures/F01_FINAL_CRPS_RANKING.pdf){ width=88% }

# 13. Mechanistic ablations

The registered inner-validation CRPS values were:

| Variant | Description | CRPS |
|:--|:--|--:|
| M00 | full internal candidate | 0.4936537278 |
| M01 | shared output router | 0.4947751099 |
| M02 | query-blind router | 0.4942846995 |
| M03 | no global expert | 0.5028269126 |
| M04 | uniform expert mixture | 0.4973791476 |
| M05 | aggregate then predict | 0.5128284325 |
| N04 | frozen Perceiver comparator | 0.5126423152 |

Under the frozen mechanism gate, removal of the support-level probabilistic mixture caused the largest registered loss, supporting the conclusion that explicit mixture preservation was essential for the selected construction. Learned support retrieval and the global expert were contributory. Family-specific routing and explicit query-conditioned routing were weak or redundant. These interventions probe computational dependence; they do not provide full causal interpretability.

# 14. Contemporary controlled comparisons

The corrected post-hoc development benchmark used frozen G0/S8 inputs and reports three-seed means:

| Model | CRPS | Qualification |
|:--|--:|:--|
| MURO | 0.48410769389303887 | frozen PHASECAST model |
| PHASECAST-F1 | 0.502135345785436 | frozen historical model |
| STNP | 0.5340186549501261 | valid controlled adaptation |
| TNP | 0.5423429045063833 | valid controlled adaptation |
| LBANP | 2.559984987696866 | valid but unfavorable adaptation |
| TACTiS-2 | excluded | nonconverged |
| CopFITi | excluded | nonconverged |

This table is permanently qualified as a **post-hoc development benchmark with incomplete contemporary coverage**. No valid contemporary copula or joint-density comparator survived the controlled process. Results from other papers, tasks, or datasets are not numerically comparable to this table.

![Corrected controlled development comparison.](../../results/sota_final/figures/F09_MODEL_FAMILY_COMPARISON.pdf){ width=90% }

# 15. Novelty positioning

The literature audit separates primitives from construction. Sets, attention, retrieval, Gaussian mixtures, global priors, expert models, and ensembles are established ideas. Neural Processes provide context-conditioned probabilistic prediction; attentive variants learn query-to-context relevance; mixture-of-expert Neural Processes introduce latent expert structure; Matching Networks preserve example identity for weighted prediction; mixture-density networks model conditional multimodality; scalable Gaussian processes and Perceiver-based models provide close RSO forecasting precedents.

MURO’s defensible distinction is the complete composition: observation identities instantiate predictive distribution components through shared expert parameters; a learned group-specific query-blind router weights those components; a query-conditioned global component is present; and exact output mixtures are preserved for a future independent-pass signature. Within the scoped primary-source search completed 2026-08-10, no direct match to this complete construction was identified. This is a scoped distinctive-combination conclusion with close precedents, not universal priority.

![Closest conceptual families and overlap boundaries.](../../results/novelty/figures/NFIG07_PRIOR_ART_OVERLAP.pdf){ width=92% }

\newpage

# 16. Negative results

Negative evidence shaped the final project:

- Stored G1 observation geometry did not justify the original geometry-conditioned claim under the frozen M1 protocol.
- The hierarchical raw-point Transformer H01 underperformed the signature-level Perceiver comparator and failed both registered M2 routes.
- Latent self-attention did not provide a beneficial attribution result under the frozen P18 gate.
- Family-specific routing and explicit query-conditioned routing were weak or redundant in the registered MURO mechanism study.
- TACTiS-2 and CopFITi adaptations did not converge under the controlled completion rules and were excluded transparently.
- The independent final-test process stopped because a required stress cohort was empty; no valid final F1 or MURO gate was computed.

These outcomes are not hidden or rephrased as success. They define the scientific boundary of the disclosure.

# 17. Scientific limitations

1. Evidence is development-based within one principal data source.
2. The independent MMT confirmatory test was technically inconclusive; F1 and MURO final gates remain not evaluated.
3. The contemporary benchmark is retrospective and incomplete because no valid copula-family comparator completed the controlled protocol.
4. No independent external sensor, site, or institution validation has been completed.
5. MURO reports factorized marginal mixtures, not a coupled 39-dimensional joint distribution.
6. The phase-invariant target does not uniquely identify a raw future light curve, attitude, shape, material, or physical cause.
7. Router weights are not causal explanations.
8. Runtime, memory, checkpoint size, and operational latency were not established as deployment evidence.
9. MMT source-rights confidence remains medium; raw data, individual curves, reconstructive subsets, and identifiers are not redistributed.
10. The literature audit is scoped through 2026-08-10 and cannot establish universal exhaustiveness.

No global state-of-the-art, universal-priority, operational-deployment, or physical-reconstruction claim is made.

# 18. Reproducibility and provenance

The canonical scientific repository remains private and preserves the reviewed research history. The clean public priority repository contains only this technical disclosure, project-authored figures, aggregate result summaries, claim boundaries, citation metadata, and cryptographic provenance.

**Research provenance**

- Canonical scientific repository: private.
- Canonical publication freeze commit: 49c728062424d9859f648ef5ed36acca3b3613aa.
- Public priority record: https://github.com/alejandromuro2000-wq/PHASECAST-MURO.
- Public technical disclosure DOI: 10.5281/zenodo.21869975.
- Restricted research archive DOI: 10.5281/zenodo.21870059.
- Restricted archive SHA-256: `277e2a8e32554cfa9a2f742673782781c62292e399be424b3789a6a372b9c6b4`.

The archive hash identifies the exact sanitized research snapshot deposited with the restricted record. It supports integrity checking and chronology; it does not prove legal ownership, patentability, or freedom to operate.

The sanitized archive excludes raw datasets, individual predictions and targets, checkpoints, P25 quarantine, credentials, caches, downloaded papers, dependency trees, and browser state. The public repository excludes the full implementation and canonical Git history.

# 19. Conclusions

PHASECAST formalizes future independent-pass photometric forecasting as probabilistic prediction of a 39-dimensional phase-invariant signature. MURO preserves historical supports as support-indexed predictive components, learns group-specific support routing, includes a global component, and retains the exact mixture across both supports and independently trained seeds.

The frozen development evidence favored MURO over F1 under object-macro CRPS and registered object-level inference. Mechanism interventions supported the importance of explicit mixture preservation and bounded roles for retrieval and the global expert. The literature audit supports a scoped distinctive-combination position with strong conceptual precedents.

The evidence boundary is equally important: the final test did not complete validly, contemporary coverage is incomplete, external validation is absent, and the target is not a physical reconstruction. This disclosure therefore provides a citable, dated and hash-verifiable scholarly account of the architecture, evidence, negative results, and limitations without releasing governed scientific payloads or claiming more than the frozen record supports.

\newpage

# References

1. C. M. Bishop. *Mixture Density Networks*. Aston University Technical Report NCRG/94/004, 1994.
2. O. Vinyals, C. Blundell, T. Lillicrap, and D. Wierstra. “Matching Networks for One Shot Learning.” NeurIPS, 2016.
3. M. Garnelo, D. Rosenbaum, C. Maddison, et al. “Conditional Neural Processes.” ICML, 2018.
4. H. Kim, A. Mnih, J. Schwarz, et al. “Attentive Neural Processes.” ICLR, 2019.
5. T. Nguyen and A. Grover. “Transformer Neural Processes: Uncertainty-Aware Meta Learning Via Sequence Modeling.” ICML, 2022.
6. Q. Wang and H. van Hoof. “Learning Expressive Meta-Representations with Mixture of Expert Neural Processes.” NeurIPS, 2022.
7. L. Feng, H. Hajimirsadeghi, Y. Bengio, and M. O. Ahmed. “Latent Bottlenecked Attentive Neural Processes.” ICLR, 2023.
8. I. R. Goumiri, A. L. Muyskens, B. W. Priest, and R. E. Armstrong. “Light Curve Forecasting and Anomaly Detection Using Scalable, Anisotropic, and Heteroscedastic Gaussian Process Models.” AMOS, 2023.
9. K. Groves et al. “A Self-Supervised Framework for Space Object Behaviour Characterisation.” arXiv:2504.06176, 2025.
10. J. Kyselica et al. “RoBo6: Standardized MMT Light Curve Dataset for Rocket Body Classification.” NeurIPS ML4PS Workshop, 2024.
11. J. Stuermer et al. “Photometric Space Object Classification via Deep Learning Algorithms.” *Acta Astronautica*, 2021. DOI: 10.1016/j.actaastro.2021.05.008.

The public priority repository contains the complete scoped bibliography and provenance matrix used for the final positioning audit.
