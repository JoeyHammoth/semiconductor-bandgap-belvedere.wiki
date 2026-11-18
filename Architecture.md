# Architecture

A static SvelteKit 3 site on GitHub Pages. No server, database, accounts or paid API at any stage. Inference runs client-side: Rust compiled to WebAssembly in a small pool of Web Workers; the GPU is reserved for visuals and particle inference.

## Data flow

```mermaid
flowchart LR
  subgraph Offline[Offline: free compute]
    Data[Hash-pinned data] --> Refs[NumPyro + dynesty references]
    Data --> Train[Train NPE]
    Train --> Weights[Quantised weights]
  end
  subgraph Browser[Static site]
    UI[SvelteKit UI] --> Scenes[WebGPU / WebGL2 scenes]
    UI --> Workers[Worker pool]
    Workers --> WASM[Rust WASM core]
  end
  Refs --> WASM
  Weights --> WASM
  Data --> UI
```

## Repository layout

```text
crates/bgo-*      physics, AD, inference, information, OT, state space, NN, EPM, WASM
web/              SvelteKit app: engine, scenes, UI, state
train/            simulator, NPE training, reference posteriors, exports
data/             raw/clean runs, schema.json, manifest.json
docs/             model, architecture, validation, a11y, licences, data, ADRs
source/           immutable input material (report, handout, design document)
scripts/          size budgets, data hashing
.github/workflows ci.yml, deploy.yml
```

## Boundaries

| Boundary | Contract | Reason |
|---|---|---|
| Web ↔ worker | structured messages, transferable typed arrays | no shared memory on Pages |
| Worker ↔ Rust | `wasm-bindgen` functions on `Float64Array` views | avoid per-element marshalling |
| Offline ↔ site | committed JSON, weights, golden vectors with hashes | reproducible, no backend |
| Scene ↔ engine | scenes request numbers, never compute physics | every visual traces to a computation |

## Worker model

GitHub Pages cannot send COOP/COEP headers, so there is no `SharedArrayBuffer` and no WASM threading. Parallelism is several workers, each with its own WASM instance; chains map to workers. The pool is `min(hardwareConcurrency − 1, 4)`, 2 on mobile. Cancellation terminates and respawns the worker. Seeds are deterministic and part of the URL state.

Compiling the module once and transferring the `WebAssembly.Module` to each worker is the target design; the current shell loads the glue per worker and is tracked in the Phase 0 WASM ticket.

## State

Model, dataset, slider values and seeds live in a URL-hash permalink (CBOR + deflate planned; base64url JSON today). Heavy results are cached in IndexedDB keyed by content hash. There are no accounts and no cookies.

## Degradation

| Capability | Preferred | Fallback 1 | Fallback 2 |
|---|---|---|---|
| Hero | WebGPU compute | WebGL2 stateless particles | static diagram |
| SVGD | WebGPU kernels | WASM pairwise (n ≤ 256) | replay |
| 3D scenes | WebGPURenderer | WebGL2 | SVG |
| Band structure | CPU worker | fewer k-points | precomputed |
| Inference | Rust MCLMC | fewer chains | precomputed posteriors |

The status bar names the active path. Every scene ships an accessible table and a reduced-motion state.

## Budgets (gzip)

| Asset | Budget |
|---|---|
| Initial JS / CSS | 150 KB / 30 KB |
| Core WASM | 700 KB |
| NPE weights | 700 KB |
| three.js (lazy) | 250 KB |
| Fonts | 150 KB |
| Datasets | 2 MB |
| Total site | 60 MB |

`scripts/size-budget.mjs` enforces these in CI. Current scaffold: 38.2 KB JS, 2.8 KB CSS, 94.0 KB fonts, 138.9 KB total.

Full detail: [`docs/architecture.md`](https://github.com/JoeyHammoth/semiconductor-bandgap-belvedere/blob/main/docs/architecture.md).
