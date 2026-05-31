---
id: 20260601_daily
type: daily
tags: [daily]
created: 2026-06-01
updated: 2026-06-01
---

# 2026-06-01 — Engineering Daybook

## Morning Intentions

- [ ] Finish the V60 recipe testing I started yesterday
- [ ] Review the coffee extraction note and cross-link to water temperature
- [ ] Start ADR for choosing a grinder

---

## Work Log

**09:15** — Ran three V60 extractions at different bloom times (20s / 30s / 45s). The 30s bloom produced the most even extraction by taste; the 20s was slightly sour in the first half of the cup. Measured TDS with the refractometer: 1.31% / 1.38% / 1.35%. Consistent with the bloom-degassing hypothesis.

**10:40** — Updated [[20260601_bloom-step-degasses-co2-before-extraction]] with actual measurements. Promoted confidence from `medium` to `high`.

**11:20** — Read Scott Rao's chapter on grinder geometry. The flat vs conical distinction is less about flavour and more about grind distribution shape. Flat burrs → bimodal (fines + coarses); conical → more unimodal. Saved raw clip to `raw/rao-coffee-roasting-grinders.md`.

**14:00** — Started writing [[20260601_burr-geometry-more-important-than-burr-material]]. Not finished — needs the section on particle size distribution differences.

---

## What I Learned Today

1. Bloom time has a measurable effect on TDS even with identical grind and ratio — 30s vs 20s produced +0.07% TDS difference across three trials.
2. "Flat burr = clarity, conical burr = sweetness" is folk wisdom with a mechanistic basis: particle size distribution, not burr shape per se.

---

## To Migrate

- [ ] Bloom measurement data → update `20260601_bloom-step-degasses-co2-before-extraction` (done)
- [ ] Burr geometry note → finish and publish `20260601_burr-geometry-more-important-than-burr-material`
- [ ] Rao raw clip → process into wiki note next session

---

## Tomorrow

- Continue burr geometry note
- Test the 93°C vs 96°C extraction experiment (same grind, same ratio)
