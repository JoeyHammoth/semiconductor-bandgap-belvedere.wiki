# Band-Gap Observatory

**A browser-native, zero-backend instrument for interrogating a real diode-thermometry measurement.**

> Given a real, imperfect measurement, how much do we actually know about the band gap, which assumptions does the data support, and what should we measure next?

An undergraduate lab measures a diode's forward voltage while a Peltier stage sweeps temperature, fits a straight line, and reads the intercept as the band gap. That analysis assumes an ideal diode, a temperature-independent prefactor, no series resistance and no sensor lag. This project tests those assumptions against the data.

The likely honest headline is **sloppiness**: over a 60–100 K window around room temperature, the gap, the prefactor and the ideality are nearly collinear, so the intercept constrains a mixture rather than the gap alone.

## Status

| Phase | State |
|---|---|
| 0 — Walking skeleton | **in progress**: repo, docs, CI, shell, worker pool done; data and physics audits open |
| 1 — Physics, AD, sampler, hero | planned |
| 2 — Evidence, sloppiness, swarm | planned |
| 3 — Amortised inference, **v0.1.0** | planned |
| 4–7 | planned |

The site is not yet deployed with real data. Until consent and attribution are resolved it runs in simulator mode.

## Start here

- [Architecture](Architecture) — what runs where, and why there is no server
- [Physics and models](Physics-and-Models) — the forward model and M0–M6
- [Inference and validation](Inference-and-Validation) — samplers, evidence, calibration, tolerances
- [Data and provenance](Data-and-Provenance) — schema, hashing, consent gate
- [Deployment](Deployment) — GitHub Pages, base path, budgets
- [Roadmap](Roadmap) — phases, tickets, definition of done
- [Contributing](Contributing) — workflow and invariants
- [Glossary](Glossary) — shared vocabulary

## Repository documents

The wiki summarises. The normative documents live in the repository:

| Document | Contents |
|---|---|
| [`README.md`](https://github.com/JoeyHammoth/semiconductor-bandgap-belvedere#readme) | framing, honesty statement, quickstart |
| [`docs/model.md`](https://github.com/JoeyHammoth/semiconductor-bandgap-belvedere/blob/main/docs/model.md) | model specification |
| [`docs/architecture.md`](https://github.com/JoeyHammoth/semiconductor-bandgap-belvedere/blob/main/docs/architecture.md) | boundaries, budgets, invariants |
| [`docs/validation.md`](https://github.com/JoeyHammoth/semiconductor-bandgap-belvedere/blob/main/docs/validation.md) | claims, tests, tolerances, status |
| [`docs/physics-audit.md`](https://github.com/JoeyHammoth/semiconductor-bandgap-belvedere/blob/main/docs/physics-audit.md) | what the lab numbers mean (open) |

## What this is not

No new physics, no claim to beat published band gaps, no server, no accounts, no tracking, no control of real hardware from the public site. Every number must trace to code, a hash-pinned dataset and a commit.
