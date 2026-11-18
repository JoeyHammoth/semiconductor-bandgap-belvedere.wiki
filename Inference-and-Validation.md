# Inference and validation

## Engines

| Engine | Role | Tier |
|---|---|---|
| MCLMC | in-browser sampler: unit-norm velocity, built-in energy diagnostic, no tree building | T1 |
| Nested sampling | evidence `ln Z`, Bayes factors, Occam penalty | T1 |
| NPE (spline flow) | millisecond amortised posteriors, with SBC, TARP and OOD checks | T1 |
| SVGD | deterministic particle inference, visual and educational | T2 |
| Sinkhorn / sliced W2 | posterior comparison and morphing | T2 |
| UKF + RTS | latent junction temperature and marginal likelihood | T2 |
| Hankel-DMDc | data-driven thermal time constants | T2 |

NumPyro NUTS is the offline ground truth, never the shipped sampler. There is a dual-averaging HMC fallback if MCLMC proves fragile.

## Why microcanonical

The posterior is low-dimensional and smooth but strongly correlated. MCLMC keeps dynamics on a constant-energy surface, so energy conservation is a live diagnostic and adaptation is simple. That is fewer lines to audit than NUTS, and it makes a better talking point than a black-box sampler.

## Diagnostics are gates, not decoration

The "converged" badge requires split R-hat, bulk ESS and energy error to pass. A failed diagnostic hides the badge. The energy-error trace is rendered as an oscilloscope during sampling.

## Model comparison

Evidence (`ln Z`) and PSIS-LOO answer different questions: evidence is prior-sensitive and penalises complexity automatically; LOO is predictive. When they disagree, the ledger says so and shows prior sensitivity. `M2` versus `M2b` is expected to be indistinguishable over a 270–380 K window, which is a result, not a failure.

## Validation

Each claim has a test, a tolerance and an evidence location in [`docs/validation.md`](https://github.com/JoeyHammoth/semiconductor-bandgap-belvedere/blob/main/docs/validation.md). Headline tolerances:

| Claim | Tolerance | Status |
|---|---|---|
| AD derivatives vs finite differences | 1e-8 (first), 1e-6 (second) | pending |
| MCLMC vs NUTS (M0–M4) | mean ≤ 0.05 σ, sd ≤ 0.10 σ | pending |
| Nested sampling vs closed form | ≤ 0.2 nats | pending |
| Nested sampling vs dynesty | ≤ 0.3 nats | pending |
| SBC rank uniformity | chi-square p > 0.01 | pending |
| TARP coverage | max deviation ≤ 0.03 | pending |
| M0 vs report Table 1 | within report uncertainty, ≤ 0.02 eV | pending |
| Si/Ge band edges vs literature EPM | ≤ 0.1 eV, ordering exact | pending |

**Pending means the test does not exist yet.** Nothing on the site may claim a result this table has not measured.

## Calibration honesty

NPE is shown with its calibration evidence, not just its speed: SBC rank histograms, TARP coverage, and an out-of-distribution warning based on the embedding distance. An instant posterior that is miscalibrated is worse than no instant posterior.
