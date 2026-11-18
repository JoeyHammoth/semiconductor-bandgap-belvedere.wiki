# Physics and models

## Forward model

```
V = I·R_s + n·V_T·ln(I / I_s(T) + 1),        V_T = kT/q
I_s(T) = B·T^η·exp( −E_g(T) / (n_a·k·T) )
```

Ideal limit (`n = n_a = 1`, `R_s = 0`, `I ≫ I_s`):

```
V(T) = (kT/q)·[ln(I/B) − η·ln T] + E_g(T)/q
```

With `η = 0` and constant `E_g`, this is the lab's straight line. **That condition is the whole argument**: the intercept equals `E_g/q` only under those assumptions, and the project measures how far the real data sits from them.

## Gap models

Varshni: `E_g(T) = E_g(0) − αT²/(T+β)`

Bose–Einstein (single effective phonon, Viña et al. 1984): `E_g(T) = E_B − a_B[1 + 2/(exp(Θ_B/T) − 1)]`

The two are alternatives, not nested, and are compared by evidence and out-of-sample prediction.

## Model variants

| ID | Description |
|---|---|
| M0 | lab model: linear `V`–`T`, ideal diode |
| M1 | + prefactor `T^η` |
| M2 | + Varshni gap |
| M2b | Bose–Einstein gap instead of Varshni |
| M3 | + ideality `n` |
| M4 | + series resistance `R_s` |
| M5 | + sensor lag / latent junction temperature |
| M6 | + state-space GP discrepancy |

## The audit, and why it is open

The report reads the straight-line intercept as the gap and compares against 1.12 eV (Si) and 0.67 eV (Ge). Those may be **room-temperature** gaps, while the fit's intercept is an extrapolation to `T = 0`. The Varshni `α = 7.02×10⁻⁴ eV/K, β = 1108 K` pair is usually quoted with `E_g(0) ≈ 1.16 eV`.

Until the primary sources are checked, public copy says "the fitted intercept", never "the band gap at 0 K". The audit note is [`docs/physics-audit.md`](https://github.com/JoeyHammoth/semiconductor-bandgap-belvedere/blob/main/docs/physics-audit.md); the task is Phase 0 issue #11.

## Colour

`λ[nm] = 1239.84 / E[eV]`. Spectra become sRGB through the analytic CIE 1931 fit (Wyman, Sloan and Shirley 2013). Si and Ge gaps are infrared, so they render in false colour with an explicit badge rather than a fake visible colour.

## What is implemented today

`bgo-physics` contains thermal voltage, Celsius/kelvin and eV/joule conversions, photon wavelength, the Varshni gap and the ideal constant-current voltage, with host tests. The rest of the model is specified but not implemented; see the Phase 1 epic (#2).
