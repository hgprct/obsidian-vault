---
title: "UQ & failure detection for VLAs and WAMs: signal sources, purposes, scope"
date: 2026-10-16
tags:
  - robotics/VLA
  - robotics/WAM
  - uncertainty-quantification
  - failure-detection
aliases:
  - VLA WAM UQ summary
---

# UQ & failure detection for VLAs and WAMs: signal sources, purposes, scope

Organized by **where the signal comes from**, so each source of information appears once, with its uses and scope.

> [!info] Legend
> - ✓ at least one paper discussed demonstrates it
> - ○ transfers in principle (the same architectural component exists) but no paper found doing it
> - — does not apply

## Summary table

| Where the signal comes from   | Source of information                         | Example measures (papers)                                                                                                                        | Purposes                                                         | VLA                      | WAM                                                   |
| ----------------------------- | --------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------ | ---------------------------------------------------------------- | ------------------------ | ----------------------------------------------------- |
| **Policy output**             | Token probabilities / entropy                 | Max/avg token entropy, perplexity, Platt-scaled confidence (Zollo; INSIGHT; SCALE; SAFE baselines)                                               | Calibrated success confidence · help request · adaptive sampling | ✓ (AR-token only)        | ○ (AR WAMs, e.g. WorldVLA)                            |
|                               | Dispersion of sampled actions                 | Action-chunk entropy, sample variance (FIPER; sample-consistency baselines)                                                                      | Failure prediction · candidate selection                         | ✓ (flow/diffusion heads) | ○ (WAM action heads are also flow/diffusion)          |
|                               | Temporal consistency of actions               | Overlap consistency between chunks (VLA-FAIL), action entropy and mutual information over time (Tri-Info), trajectory instability (Valle et al.) | Failure prediction                                               | ✓                        | ○                                                     |
|                               | Learned variance head                         | Heteroscedastic action variance (LM-X)                                                                                                           | Failure warning · hesitation detection                           | ✓                        | ○                                                     |
| **Model parameters**          | Disagreement between model variants           | Velocity-field disagreement across an ensemble (VFD), weight perturbation (2606.20754)                                                           | Epistemic UQ → failure prediction · active fine-tuning           | ✓                        | ○                                                     |
| **Policy internals**          | Hidden states, supervised with outcome labels | Probes on latents (SAFE, SAFECAST, Hide-and-Seek, FailureSpot, Early Warning, memory-state probe)                                                | Failure prediction · early abort                                 | ✓                        | ○                                                     |
|                               | Hidden states, novelty w.r.t. training data   | RND (FIPER), Mahalanobis distance (VLA-FAIL), ID/OOD + shift classifier (VLA-Scope)                                                              | Failure prediction · OOD / shift diagnosis                       | ✓                        | ○                                                     |
|                               | Value / success estimator                     | TD-learned value (TD calibration), value heads (π*0.6, Cosmos Policy)                                                                            | Calibrated success confidence · planning (best-of-N)             | ✓                        | ✓ (Cosmos Policy)                                     |
|                               | Task-progress estimator                       | Progress head (LM-X), environment-state progress monitor (TempoWAM)                                                                              | Adaptive execution · failure warning                             | ✓                        | ✓ (TempoWAM)                                          |
| **External models**           | Verifier / reward model on candidate actions  | VLM verifier (RoboMonkey), process reward (RoVer), 3D verifier (VeriSpace), self-consistency KL (MG-Select), learned risk predictor (BOKBO)      | Action selection · abstention with risk control                  | ✓                        | ○                                                     |
|                               | Safety critic / runtime verifier              | HJ safety critic (ShieldVLA), learned safety verifier (Pre-VLA)                                                                                  | Intervention / fallback                                          | ✓                        | ✓ (Pre-VLA covers world-model rollouts)               |
|                               | External world model monitoring the policy    | Predicted latents read by a detector (Foresight, FARM, ContactGuard), prediction–observation nonconformity (FoMo-FD, Foundational WM, Gauge)     | Failure prediction · pre-contact intervention · OOD flagging     | ✓ (policy-agnostic)      | ○ (a WAM could monitor itself with its own predictor) |
|                               | VLM judge on video                            | Outcome classification + explanation (AHA, ARMOR, RAFAIL; benchmarked by FailBench)                                                              | Outcome detection · reward / relabeling · recovery               | ✓                        | ✓ (policy-agnostic)                                   |
|                               | Language planner probabilities                | Conformal set over interpretations (KnowNo, LAP), ambiguity / false-premise flags (IVA, Ask-to-Clarify)                                          | Clarification request                                            | ✓ (planner / VLA level)  | — (not addressed)                                     |
| **World model / imagination** | Uncertainty of the world model itself         | Proper-scoring-rule confidence maps (C³), epistemic threshold (latent safety filters)                                                            | Trust in imagination · OOD detection · safety filtering          | —                        | ✓ (world models; not yet inside a WAM policy)         |
|                               | Imagined future vs observed future            | Learned consistency verifier (FFDC-WAM)                                                                                                          | Adaptive execution (chunk length, replanning)                    | —                        | ✓                                                     |
|                               | Imagined future vs executed action            | Action shift vs imagination shift (BadWAM)                                                                                                       | Attack detection / robustness check                              | —                        | ✓                                                     |
|                               | Track record of past predictions              | Prediction claims settled against outcomes (DreamLedger)                                                                                         | Refuse imagination                                               | —                        | ✓                                                     |
|                               | Worst-case prediction error search            | Adversarial search over valid inputs (BasinLens)                                                                                                 | Offline stress-testing                                           | —                        | ✓                                                     |

## The same information, read by purpose

| Purpose                                  | Sources used                                                                                                                              | Scope                                                                |
| ---------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------- |
| **Failure prediction / monitoring**      | Action dispersion, temporal consistency, variance head, ensembles, hidden-state probes, novelty scores, external world models, VLM judges | Almost entirely VLA; WAMs only as monitored by external world models |
| **Calibrated success confidence**        | Token probabilities, value estimators                                                                                                     | VLA; WAM only via value heads (Cosmos Policy)                        |
| **Abstention / help request**            | Token-uncertainty series (INSIGHT), K-sample risk predictor (BOKBO)                                                                       | VLA only                                                             |
| **Action selection (test-time scaling)** | Verifiers, reward models, self-consistency, value (best-of-N)                                                                             | VLA; WAM via value-based planning                                    |
| **Intervention / fallback / recovery**   | Safety critics, runtime verifiers, failure scores feeding a recovery step                                                                 | VLA mostly; Pre-VLA covers world-model rollouts                      |
| **Adaptive execution**                   | Imagination–reality consistency, task progress                                                                                            | WAM (FFDC-WAM, TempoWAM)                                             |
| **Clarification**                        | Planner probabilities, ambiguity flags                                                                                                    | VLA / planner only                                                   |
| **Training / data**                      | Ensembles (active fine-tuning), failure rollouts (FACT, LM-X), VLM judges (relabeling)                                                    | Both                                                                 |
| **Trusting imagination**                 | World-model self-uncertainty, track record                                                                                                | WAM / world models                                                   |

## Takeaways

- **Most VLA signals should transfer to WAMs, but none has been tested there.** WAM action heads are flow or diffusion models, so action dispersion, temporal consistency, ensembles and hidden-state probes all apply architecturally. Every ○ in the WAM column is an untested transfer.
- **WAMs have signals VLAs lack.** The three imagination rows (vs reality, vs action, track record) exist only because WAMs predict the future. They are used for execution scheduling and security, not yet as calibrated uncertainty or failure prediction.
- **Purposes are unevenly covered.** Failure prediction dominates. Abstention with a formal guarantee has one paper (BOKBO, simulation only). Intervention that measurably improves success is rare: the memory-probe paper (Predictable Before Action) found that none of four interventions helped reliably.

> [!warning] Evidence basis
> Built from abstracts and excerpts, not full texts. "✓" reflects what papers claim to demonstrate; evaluation details for several entries (e.g. VFD, ShieldVLA, Pre-VLA, FFDC-WAM) were not verified in full text.

## Related notes

- [[vla-architecture-taxonomy]]
- [[vla-wam-feature-coding]]
- [[vla-wam-architectural-diagnostic]]
- [[vla-wam-sim-vs-real-census]]
