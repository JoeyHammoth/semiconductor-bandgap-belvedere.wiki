# Contributing

Personal project, scientific-codebase conventions: claims traceable, budgets enforced, nothing shipped unverified.

## Setup

```bash
cd web && npm ci
rustup target add wasm32-unknown-unknown
cargo test --workspace
cd ../train && uv sync     # optional, offline references
```

Node 24 and the Rust toolchain pinned in `rust-toolchain.toml` are expected. If Rust is unavailable, CI is the verifier — say so in the PR rather than claiming a local pass.

## Checks

```bash
cargo fmt --all -- --check
cargo clippy --workspace --all-targets -- -D warnings
cargo test --workspace

cd web
npm run check
npm run test
BASE_PATH=/semiconductor-bandgap-belvedere npm run build
node ../scripts/size-budget.mjs
node ../scripts/hash-data.mjs --check
```

## Workflow

1. Branch from `main`: `phase-N/<topic>` or `<type>/<topic>`.
2. Commits scoped and imperative: `physics: add Varshni inverse`.
3. PR states the linked issue, acceptance criteria, evidence and blast radius.
4. Merge only with green CI, including budgets and accessibility.

## Invariants

- No server, database, paid API or account system.
- No `SharedArrayBuffer` or COOP/COEP dependency.
- Scene code never computes physics; it asks the engine.
- Every published number traces to code, a hash-pinned dataset and a commit.
- Datasets and weights are plain files under 10 MB; never Git LFS.
- A failed sampler diagnostic hides the "converged" badge.
- New browser dependencies need a row in `docs/licences.md` in the same PR.
- Update `docs/validation.md` when a claim becomes measurable; mark **verified** only with committed evidence.

## Data and figures

Do not commit new experimental data without recorded consent and attribution. The public site stays in simulator mode until that is resolved.

## Reporting

Use the issue templates. Security issues go through the private advisory flow in `SECURITY.md`, not public issues.
