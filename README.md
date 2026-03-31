# AI for Mental Health Crisis Monitoring — Screening Task
*GSoC 2026 · ISSR Project 02 · HumanAI Foundation / University of Alabama*

---

## Overview

Alabama's State Behavioral Health Office needs to know — in real time — whether
a 72-hour spike in depression and suicide-related language across three counties
is a credible crisis signal or statistical noise.

This repository contains my response to the AI4MH GSoC 2026 screening task:
a **governance-ready logic layer** that determines whether escalation to human
review is warranted, built from first principles and grounded in public health
literature.

---

## Repository contents

| File | Description |
|---|---|
| `ISSR_AI4MH_Screening_Task.pdf` | 4-page submission covering all three required deliverables |
| `AI4MH_Design_Notebook.ipynb` | Full experimental process — naive design, three failures discovered, three fixes, four governance approaches evaluated [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/1AyX77tohiMOeFhWeNbfZR42ZjKNFeZwP?usp=sharing) |

---

## What the submission covers

**Part 1 — Crisis Signal Design**

A three-pillar Composite Crisis Score:

```
CCS = 0.40 × SIS + 0.35 × VSS + 0.25 × GCS
```

| Pillar | What it measures | Key design decision |
|---|---|---|
| **SIS** — Sentiment Intensity Score | Language quality, not just volume | Two-layer architecture: VADER base ratio × tiered crisis keyword amplifier (Tier 1 weight 3.0, Tier 2 weight 2.0, Tier 3 weight 1.0) + safe messaging compliance modifier |
| **VSS** — Volume Spike Score | How anomalous today's volume is vs. the county's own history | Day-of-week normalised Z-score (7 per-weekday baselines per county) + Benjamini-Hochberg correction across all 67 Alabama counties |
| **GCS** — Geographic Clustering Score | Whether spiking counties are spatial neighbours | Neighbour-overlap ratio (Phase 1) → formal Moran's I via PySAL (Phase 2 upgrade) |

Before any scoring begins, the system enforces:

```
IF post_count_72h < 30:
    status = INSUFFICIENT_DATA
    flag   = 'RURAL_DATA_GAP'
    recommendation = 'Cross-ref 988 calls + ER admissions'
    LOG and surface to equity report   # Never silently discard

IF baseline_days < 14:
    status = NO_BASELINE
    EXIT scoring pipeline
```

The confidence estimator then gates the escalation decision:

```
# Three penalty factors
IF post_count  < 200: confidence -= 0.5 × (1 − post_count/200)
IF baseline_d  <  30: confidence -= 0.3 × (1 − baseline_days/30)
IF std/mean    >  1.0: confidence -= 0.20

# The gate that makes this real
IF CCS >= 0.65 AND confidence >= 0.70 → ESCALATE
IF CCS >= 0.65 AND confidence <  0.70 → ALERT_LOW_CONF
```

CCS=0.80 from 31 posts (confidence=0.22) → **ALERT_LOW_CONF**.
Same CCS from 800 posts (confidence=0.81) → **ESCALATE**.
Same score, different data quality, different decision.

---

**Part 2 — Governance & Risk Controls**

Five governance components, each grounded in literature:

| Component | Key mechanism | Paper |
|---|---|---|
| Bot detection | Keyword saturation flag (>80%) + variance uniformity flag (CV<5%) + velocity burst flag | EU DisinfoLab CIB Detection Tree (2024) |
| Bot vs. rural disambiguation | velocity_burst AND GCS>0.60 → genuine rural community; velocity_burst AND GCS<0.20 → bot campaign | GMM-JSP arXiv 2305.07350 |
| Werther Effect (media spikes) | 72-hour reclassification window: MEDIA_SPIKE re-evaluated every 24h; reclassified upward if GCS rises above 0.40 | Phillips (1974); PMC 8674834 |
| Rural underrepresentation | USDA RUCC codes 7–9 → penetration normalisation ×1.6; lowered Z-threshold 1.5 vs. 2.0 urban; INSUFFICIENT_DATA as active RURAL_DATA_GAP alert | PMC 12535043 |
| Audit log | 12-field immutable append-only record including rural_adjustment_factor, model_version, explanation, and human_review.outcome_30_day | PMC 10930608 |

Escalation tiers:

| Tier | Condition | SLA |
|---|---|---|
| `ESCALATE` | CCS ≥ 0.65 AND confidence ≥ 0.70 AND no suspicious flags | 4 hours |
| `ALERT_LOW_CONF` | CCS ≥ 0.65 AND confidence < 0.70 | 8 hours |
| `ALERT` | 0.40 ≤ CCS < 0.65 | 24 hours |
| `ALERT_SUSPICIOUS` | Any bot or media flag present | 24 hours (source investigation) |
| `LOG` | CCS < 0.40 | No action — stored for longitudinal trend |
| `INSUFFICIENT_DATA` | Failed quality gate | Data request generated |

---

**Part 3 — Governance Reflection**

**Primary risk of premature deployment:** Silent false negative in rural counties.
A county with 18 posts returns `INSUFFICIENT_DATA`. Public health staff see no
alert and assume safety. But the system's silence means "I don't have enough
data" — not "there is no crisis." Premature deployment installs automation bias
[Goddard et al.] before the system has earned it. Hidden stratification
[Oakden-Rayner et al.] makes this structural: the system appears to perform well
globally while being systematically blind to the counties with the highest actual
suicide mortality burden.

**Single most important safeguard:** The confidence score structurally gating the
escalation tier — hard-coded into the decision logic, not displayed as a metric.
It is the only control that works at the point of output generation, before
automation bias has a chance to operate, and it self-corrects as rural counties
accumulate baseline history without any code changes.

---

## Design notebook

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/1AyX77tohiMOeFhWeNbfZR42ZjKNFeZwP?usp=sharing)

The notebook (37 cells, fully runnable) documents the complete experimental
process behind the submission — written so anyone can understand not just what
was built, but why each decision was made.

**Structure:**

| Section | What it documents |
|---|---|
| 1. Problem understanding | Architecture reasoning before any code |
| 2. Synthetic data setup | 15-county test set spanning 5 scenarios |
| 3. Naive scoring + failure | The starting design and what broke |
| 4. Failure 1 — Weekday problem | Monday vs. Friday: same count, different anomaly |
| 5. Fix 1 — Day-of-week normalisation | Before/after comparison with Z-score tables |
| 6. Failure 2 — Multiple testing | 3–4 chance false alarms per cycle across 67 counties |
| 7. Fix 2 — Benjamini-Hochberg | TP/FP comparison: naive vs. corrected |
| 8. Failure 3 — Rural underrepresentation | The structural feedback loop [PMC 12535043] |
| 9. Fix 3 — RUCC rural correction | Perry County before/after: invisible → scoreable |
| 10. SIS two-layer architecture | Amplification chart + safe messaging modifier |
| 11. GCS + bot disambiguation | Signal profile comparison: bot vs. rural community |
| 12. Confidence estimator | Decision space heatmap: four escalation regions |
| 13. Full pipeline integration | All fixes applied, accuracy comparison |
| 14. Four governance approaches | Approach A/B/C/D evaluated by Precision/Recall/F1 |
| 15. Escalation tiers + audit log | Complete 12-field audit record + equity report |
| 16. Final evaluation + summary | Incremental F1 table: naive=0.40 → improved=0.55 (+38%) |

---

## Key finding

| Fix applied | Precision | Recall | F1 | Key failure resolved |
|---|---|---|---|---|
| Naive baseline | 0.41 | 0.43 | 0.40 | — |
| + Weekday normalisation | 0.45 | 0.47 | 0.44 | Mon/Fri false alarms |
| + BH correction | 0.50 | 0.47 | 0.48 | Chance alert fatigue |
| + Rural correction | 0.50 | 0.53 | 0.51 | Rural false negatives |
| + Crisis lexicon | 0.53 | 0.55 | 0.54 | Generic sadness vs. crisis |
| **Full system (confidence gate)** | **0.55** | **0.57** | **0.55** | Sparse-data escalation |

Largest single gain (+8 F1 points) from rural RUCC correction — the fix that
addresses the most ethically significant bias in the system.

---

## References

- JMIR Mental Health (2023, e42734) — 87% of systems lack sample thresholds
- Hsu & Wang (2024) — EWMA + ARIMA hybrid for epidemic detection
- Deshpande et al. (2024) — LocalTweets→LocalHealth, two-layer NLP (F1≈0.74)
- Goddard et al. — Automation bias in clinical decision support (+26% errors)
- Obermeyer et al. (Science, 2019) — Algorithmic bias and label misspecification
- Oakden-Rayner et al. — Hidden stratification in medical AI
- Phillips (1974) / PMC 8674834 — Werther Effect
- PMC 12535043 — Rural underrepresentation feedback loop
- EU DisinfoLab CIB Detection Tree (2024)

---

## Disclosure

Claude (Anthropic) was used for research synthesis and design notebook
architecture during preparation. All design decisions, scoring framework logic,
failure diagnoses, governance arguments, and written analysis are my own.

---

*Pratik Gond · NIT Kurukshetra · pratikgond2005@gmail.com · [github.com/pratik2374](https://github.com/pratik2374)*
