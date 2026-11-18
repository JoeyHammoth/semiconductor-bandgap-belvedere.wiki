# Roadmap

Eight phases. The MVP is **v0.1.0** at the end of Phase 3. Every phase is a GitHub epic with acceptance criteria; the [project board](https://github.com/users/JoeyHammoth/projects/4) tracks status.

| Phase | Week | Ships | Epic |
|---|---|---|---|
| 0 — Walking skeleton | 1 | repo, CI/CD, Pages, tokens, data audit, physics audit | [#1](https://github.com/JoeyHammoth/semiconductor-bandgap-belvedere/issues/1) |
| 1 — Physics, AD, sampler, hero | 2 | `bgo-physics`, `bgo-ad`, MCLMC, S0, S1 | [#2](https://github.com/JoeyHammoth/semiconductor-bandgap-belvedere/issues/2) |
| 2 — Evidence, sloppiness, swarm | 3 | nested sampling, Fisher, S2, S3, S4, S10 | [#3](https://github.com/JoeyHammoth/semiconductor-bandgap-belvedere/issues/3) |
| 3 — Amortised inference and MVP | 4 | NPE engine, calibration, PWA, **v0.1.0** | [#4](https://github.com/JoeyHammoth/semiconductor-bandgap-belvedere/issues/4) |
| 4 — Thermal twin | 5 | UKF/RTS, GP discrepancy, DMDc, S6 | [#5](https://github.com/JoeyHammoth/semiconductor-bandgap-belvedere/issues/5) |
| 5 — Design and transport | 6 | EIG recommender, S5, S8, conformal | [#6](https://github.com/JoeyHammoth/semiconductor-bandgap-belvedere/issues/6) |
| 6 — Crystal to colour | 7 | EPM, DOS, S7, Bose–Einstein evidence | [#7](https://github.com/JoeyHammoth/semiconductor-bandgap-belvedere/issues/7) |
| 7 — Polish and stretch | 8 | tour, share card, cross-browser, KPM, constellation | [#8](https://github.com/JoeyHammoth/semiconductor-bandgap-belvedere/issues/8) |

## Phase 0 tasks

| Task | Issue | State |
|---|---|---|
| Repo bootstrap: workspace, docs, CI/CD, Pages | [#9](https://github.com/JoeyHammoth/semiconductor-bandgap-belvedere/issues/9) | scaffold landed in PR #17 |
| Data audit: five diode runs | [#10](https://github.com/JoeyHammoth/semiconductor-bandgap-belvedere/issues/10) | open |
| Physics audit: `E_g(0)`, Varshni/Bose–Einstein, `R_set` | [#11](https://github.com/JoeyHammoth/semiconductor-bandgap-belvedere/issues/11) | open |
| WASM walking skeleton and worker protocol | [#12](https://github.com/JoeyHammoth/semiconductor-bandgap-belvedere/issues/12) | partially landed |
| SvelteKit instrument shell | [#13](https://github.com/JoeyHammoth/semiconductor-bandgap-belvedere/issues/13) | partially landed |
| Quality gates: axe, Lighthouse, budgets | [#14](https://github.com/JoeyHammoth/semiconductor-bandgap-belvedere/issues/14) | partially landed |
| Reproduce report Table 1 | [#15](https://github.com/JoeyHammoth/semiconductor-bandgap-belvedere/issues/15) | open |

## Sequencing

- The physics audit gates public copy, not scaffolding.
- The data audit and Table 1 regression gate every claim about `E_g`.
- Stretch items (KPM alloy, symbolic regression) are droppable without affecting the story.

## Definition of done for a phase

1. Every acceptance box in the epic is checked and evidence is linked.
2. `docs/validation.md` rows owned by the phase are **verified**, not **pending**.
3. Scene has an accessible equivalent and a reduced-motion state.
4. Budgets still pass.
