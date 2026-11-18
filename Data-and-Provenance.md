# Data and provenance

Every claim must be reproducible from a hash-pinned file. `source/` is immutable input material; `data/` is the machine-readable dataset.

## Layout

```text
data/
├─ raw/<run-id>.json     recorded values + instrument configuration
├─ raw/<run-id>.md       human notes: what happened, what went wrong
├─ clean/<run-id>.json   validated, SI units, derived quantities
├─ schema.json           JSON Schema for both
└─ manifest.json         SHA-256 of every committed data file
```

Run ids look like `ge-1n60p-20240412-01`.

## Required run record

`run_id`, `material` (ge / si / led-red / led-green / led-blue), `device` part number, date, instrument block (ADC FSR and bits, `R_set`, `R_temp`, `R1`, supply), sample arrays (`t_s`, `adc_counts`, `voltage_v`, `current_a`, `temp_c`, optional `lm234_current_a`), notes and provenance (operator, consent, attribution, source file).

## Integrity

`node scripts/hash-data.mjs` regenerates the manifest; `--check` fails CI when it is stale. The site footer's "Receipts" line shows the data hash next to the commit hash and bundle size.

## Known issues in the recorded data

- Thermocouple sensitivity dominates the uncertainty; temperature is the weakest variable.
- The Peltier was paused during logging, so points are quasi-static rather than a continuous ramp.
- A 383.15 K ceiling keeps the simplified Shockley equation usable, which truncates the range and worsens the `E_g`/`ln B` degeneracy.
- The report lists two `R_set` values (`220 Ω` and `2200 Ω`); the run-to-run assignment must be recovered.
- The report's red wavelength (613 nm) disagrees with `1239.84 / 2.030 ≈ 610.7 nm`; recompute, do not copy.

## Consent gate

The data and figures come from coursework. Until consent and attribution are recorded, the **public site must run in simulator mode**. This is Phase 0 task #10 and a hard condition in `docs/data.md`.

## Units

SI internally. Temperature is kelvin inside the model; run files may store Celsius but must declare it. ADC counts are converted with the recorded FSR, never a hard-coded constant. `I = V_Rtemp / R_temp` with resistor tolerance recorded.
