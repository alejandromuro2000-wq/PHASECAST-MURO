# MURO architecture

MURO is the **Multi-pass Uncertainty-aware Retrieval Operator**. For historical supports $H={s_j}_{j=1}^K$, $K\leq8$, query context $q$, and target $y\in\mathbb{R}^{39}$, it represents dimensionwise marginal predictive distributions.

Shared support-expert parameters turn each support identity into a predictive component conditioned on $q$. A group-specific, query-blind router assigns weights to support components, while a separate query-conditioned global expert supplies a fallback component. The component distributions are retained and mixed exactly. Group-shared weights do not imply a fully coupled 39-dimensional joint distribution.

The architecture is distinctive in how shared parameters instantiate components from observations. Standard mixtures of experts usually route among a fixed expert bank; Neural Processes commonly aggregate contexts into a representation; attention combines values rather than necessarily retaining observation-indexed predictive distributions; mixture-density networks emit components from a single representation; deep ensembles mix independently trained full models. MURO combines elements adjacent to these families without claiming that any primitive is individually new.
