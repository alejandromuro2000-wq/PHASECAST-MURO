# PHASECAST / MURO

**Alejandro Natanael Muro Rubio**<br>
Universidad Autónoma de Nayarit<br>
[ORCID 0009-0006-4652-6165](https://orcid.org/0009-0006-4652-6165)

PHASECAST studies probabilistic cross-pass forecasting for resident space object photometry. MURO—the Multi-pass Uncertainty-aware Retrieval Operator—uses up to eight historical observation supports to construct support-indexed predictive components, routes them without access to the future target, adds a global component, and retains an exact dimensionwise Gaussian mixture over a 39-dimensional phase-invariant signature.

CRPS is the primary score because this is continuous probabilistic forecasting, not classification; accuracy and classification F1-score do not measure calibration or distribution quality. On the frozen development evaluation, MURO-E3 obtained object-macro CRPS **0.48000191761829913**, versus **0.49809022889330395** for PHASECAST-F1, a **3.6315330488%** relative improvement. Approximately **91.1675126904%** of development objects improved.

Within the scoped literature reviewed through 2026-08-10, no prior architecture was identified combining observation-indexed support distributions, learned support routing, a global component, and exact output mixing for future independent-pass RSO photometric forecasting. This supports a distinctive-combination conclusion; it does not make the individual primitives new.

## Evidence boundary

The evidence is development-based. The final independent MMT test was technically inconclusive because a preregistered stress stratum had no eligible objects; no confirmatory scientific gate was evaluated. The contemporary controlled benchmark is post-hoc and incomplete. No global state-of-the-art, operational validation, unique attitude/shape/material inference, or 3D reconstruction claim is made.

## What is public

This curated priority record contains the technical disclosure, research chronology, result and limitation summaries, citation metadata, and project-created figures. It does not contain implementation source, raw or processed scientific data, checkpoints, individual predictions, execution logs, or the private canonical history. PHASECAST Studio is an interactive visualization environment developed for the project; its presence is illustrative, not scientific validation.

The exact restricted research archive deposited at disclosure time is identified by SHA-256 `277e2a8e32554cfa9a2f742673782781c62292e399be424b3789a6a372b9c6b4`. The digest is an integrity and provenance fingerprint, not a statement of legal ownership.

## Citation

Muro Rubio, A. N. (2026). PHASECAST / MURO: A Support-Conditioned Probabilistic Retrieval Architecture for Cross-Pass Resident Space Object Photometric Forecasting (Version 1.0). 10.5281/zenodo.21869975.

Public technical disclosure DOI: 10.5281/zenodo.21869975<br>
Restricted archive DOI: 10.5281/zenodo.21870059<br>
Public record: https://github.com/alejandromuro2000-wq/PHASECAST-MURO

Copyright © 2026 Alejandro Natanael Muro Rubio. All rights reserved. No open-source software license is granted.
