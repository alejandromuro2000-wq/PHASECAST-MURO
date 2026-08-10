# Results summary

## Frozen development evaluation

| Model | Object-macro CRPS | Status |
|---|---:|---|
| MURO-E3 | 0.48000191761829913 | development-validated |
| PHASECAST-F1 | 0.49809022889330395 | development-validated |

Relative improvement: **3.6315330488%**. Development objects improved: **91.1675126904%**. Object-bootstrap CRPS-difference interval: **[-0.019409448957414317, -0.01677985655018284]**.

## Controlled seed-mean comparison

| Model | CRPS | Qualification |
|---|---:|---|
| MURO | 0.48410769389303887 | frozen model |
| PHASECAST-F1 | 0.502135345785436 | frozen historical model |
| STNP | 0.5340186549501261 | valid controlled adaptation |
| TNP | 0.5423429045063833 | valid controlled adaptation |
| LBANP | 2.559984987696866 | valid but unfavorable adaptation |
| TACTiS-2 | excluded | nonconverged |
| CopFITi | excluded | nonconverged |

**POST-HOC DEVELOPMENT BENCHMARK — CONTEMPORARY COVERAGE INCOMPLETE.** development-validated; independent final test technically inconclusive. No global state-of-the-art claim is made.
