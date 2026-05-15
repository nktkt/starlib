# Getting Started with starlib

`starlib` is a Lean 4 library for formally verifying succinct non-interactive arguments of knowledge (SNARKs), built around a mechanized theory of Interactive Oracle Reductions (IORs). This guide walks a new contributor or user from a fresh clone to a working build.

## 1. Prerequisites

| Tool | Purpose | Notes |
| --- | --- | --- |
| [elan](https://github.com/leanprover/elan) | Lean version manager | Installs the toolchain pinned in `lean-toolchain` automatically |
| [Lake](https://github.com/leanprover/lean4/tree/master/src/lake) | Lean build system | Bundled with Lean via `elan` |
| Python 3.12+ | Helper scripts under `scripts/` | Only required for docs / KB / blueprint tooling |
| (optional) `leanblueprint` | Render blueprint output | `python3 -m pip install leanblueprint` |

Install `elan` per upstream instructions; the first invocation of `lake` will fetch the toolchain declared in `lean-toolchain`.

## 2. Clone and bootstrap

```bash
git clone https://github.com/nktkt/starlib.git
cd starlib

# Fetch precompiled Mathlib / VCVio caches. On a cold clone this saves hours.
lake exe cache get

# Build the whole library (also runs every dependency).
lake build
```

On the first build, Lake will materialize all dependencies declared in `lakefile.toml`:

- [Mathlib](https://github.com/leanprover-community/mathlib4)
- [VCV-io](https://github.com/Verified-zkEVM/VCV-io)
- [CompPoly](https://github.com/Verified-zkEVM/CompPoly)
- [doc-gen4](https://github.com/leanprover/doc-gen4)
- [checkdecls](https://github.com/PatrickMassot/checkdecls)

## 3. Routine validation

For everyday checks use the convenience wrapper:

```bash
./scripts/validate.sh            # build + import / docs integrity checks
./scripts/validate.sh --lint     # add Lean style linting
./scripts/validate.sh --docs     # build the doc-gen4 output
./scripts/validate.sh --site     # also build the blueprint / web pages
```

See [`docs/wiki/quickstart.md`](wiki/quickstart.md) for the full validation playbook.

## 4. Where to make changes

| Area | Path | What lives here |
| --- | --- | --- |
| Reusable math | `Starlib/Data/` | Coding theory, polynomials, supporting definitions |
| IOR core | `Starlib/OracleReduction/` | Core abstractions and security theory |
| Proof systems | `Starlib/ProofSystem/` | Concrete protocols (Sum-Check, Spartan, …) |
| Commitments | `Starlib/CommitmentScheme/` | Commitments and opening arguments |
| Mathlib helpers | `Starlib/ToMathlib/` | Local extensions intended for upstreaming |
| Design docs | `blueprint/src/` | Deep design and bibliography |
| Knowledge base | `docs/kb/` | Paper notes, audits, concept pages |
| Wiki | `docs/wiki/` | Repo conventions and workflows |

`Starlib.lean` at the repo root is **generated** by `./scripts/update-lib.sh`. Do not hand-edit it.

## 5. Adding new files

```bash
# After creating Starlib/Some/New.lean
git add Starlib/Some/New.lean
./scripts/update-lib.sh           # regenerate the import list
./scripts/validate.sh             # verify nothing broke
```

`update-lib.sh` only considers tracked files and fails fast on untracked `.lean` files under `Starlib/`.

## 6. CI surface

Each push and pull request triggers the following workflows under [`.github/workflows/`](../.github/workflows):

- `ci.yml` — clean build, warm rebuild, `validate.sh`, with build-timing artifacts.
- `check-imports.yml` — verifies `Starlib.lean` matches the source tree.
- `docs-integrity.yml` — markdown link checker and `CLAUDE.md` symlink sanity.
- `docs.yml` — builds and publishes `doc-gen4` HTML.
- `build-timing-report.yml`, `summary.yml` — surface timing comparisons on PRs.
- `release-tag.yml`, `update.yml` — release tagging and dependency updates.

Running `./scripts/validate.sh` locally reproduces the bulk of what `ci.yml` checks.

## 7. Further reading

- [`README.md`](../README.md) — project overview.
- [`AGENTS.md`](../AGENTS.md) — guidance for AI / automation agents.
- [`CONTRIBUTING.md`](../CONTRIBUTING.md) — style, naming, docstrings, citation rules.
- [`ROADMAP.md`](../ROADMAP.md) — planned directions.
- [`BACKGROUND.md`](../BACKGROUND.md) — bibliographic background for the SNARK theory.
- [`docs/wiki/`](wiki/README.md) — agent-facing repo conventions.
- [`docs/kb/`](kb/README.md) — knowledge base of paper notes and audits.

## 8. Provenance

`starlib` is a continuation of [ArkLib](https://github.com/Verified-zkEVM/ArkLib) by the [verified-zkEVM](https://verified-zkevm.org/) effort. See [`FORK.md`](FORK.md) for the relationship to upstream and divergence notes.
