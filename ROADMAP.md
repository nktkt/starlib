# Roadmap

This document describes where `starlib` is heading and what kinds of contributions are most valuable. It is intentionally broader than the immediate issue tracker — items here graduate into issues once a concrete owner or design exists.

This roadmap is **living**: please open a PR if priorities shift or if a section becomes stale.

## North Star

A modular, machine-checked theory of modern SNARKs in Lean 4, with:

- Executable, composable specifications of every protocol component (IOR → committed IOR → non-interactive argument).
- Generic completeness and round-by-round knowledge-soundness theorems that survive composition and lifting.
- A clear bridge from a Lean specification to deployed Rust implementations (via [hax](https://github.com/cryspen/hax)), so that production proof systems can be tied back to their formal model.

starlib continues the trajectory set by [ArkLib](https://github.com/Verified-zkEVM/ArkLib) and reuses its mechanized core; see [`docs/FORK.md`](docs/FORK.md) for the relationship.

## Status Snapshot — 2026-05-16

- `lake build` and `./scripts/validate.sh` are green on `main` (CI on every push).
- The IOR core (`Starlib/OracleReduction/`) and composition / lifting interfaces are usable end-to-end.
- The protocols listed in **Active formalizations** below build but still contain `sorry`s — see each module's docstring for the current gap.
- The blueprint is published at <https://nktkt.github.io/starlib/blueprint/> alongside the auto-generated API docs.

## Milestones

The roadmap is organized as overlapping milestones. Items inside a milestone may run in parallel; later milestones build on earlier ones.

### M1 — Harden the active formalizations *(in flight)*

Close the existing `sorry`s in active protocols and supporting modules, in priority order:

1. Sum-Check Protocol — complete round-by-round knowledge soundness.
2. Coding-theory prerequisites used by FRI / STIR / WHIR:
   - Proximity-gap and correlated-agreement results.
   - Berlekamp–Welch existence / condition lemmas already drafted in `Starlib/Data/CodingTheory/BerlekampWelch/`.
3. Merkle trees and the `SimpleRO` commitment scheme.
4. Spartan: matrix-form R1CS, `Sparse` MV polynomial helpers, and the main theorem in `Starlib/ProofSystem/Spartan/`.
5. FRI / STIR / WHIR soundness — depends on (2).
6. Binius (binary tower fields, ring switching, FRI-Binius, basefold) — depends on (2).

Cross-cutting cleanup that supports M1:

- Eliminate non-`sorry` warnings under `Starlib/Data/` (the warning budget is enforced in CI via `scripts/check-warning-log.py`).
- Stabilize `Starlib/Data/Polynomial/` and `Starlib/Data/MvPolynomial/` APIs before downstream modules accrete more callers.
- Tighten naming and docstrings per [`CONTRIBUTING.md`](CONTRIBUTING.md).

### M2 — Transforms end-to-end

Turn an IOR specification into a non-interactive argument with mechanized security:

- **(Interactive) BCS transform**: materialize message oracles via functional commitments, batched opening arguments, and prove security generically.
- **Fiat-Shamir (duplex-sponge)**: model cryptographic sponges; prove security in the random-oracle model; integrate with `VCV-io`'s adversary abstraction.
- Worked examples: lift Sum-Check and at least one polynomial commitment (Merkle / KZG) end-to-end through the pipeline.

### M3 — New protocol coverage

Once M1/M2 are stable, broaden the protocol surface:

- **Plonk and its variants** built from zero-check / permutation-check / quotienting sub-routines via the lifting interface.
- **Folding schemes** (Nova, ProtoStar, CycleFold) on top of the IOR core.
- **Twist & Shout** lookup arguments.
- **Pairing / DLog-based** commitment schemes beyond KZG.

### M4 — Bridge to extracted implementations

- Prototype `hax` extraction for a single protocol (likely Sum-Check) and prove functional equivalence with a Rust implementation.
- Define a reproducible "spec ↔ impl" testing harness so other protocols can adopt the same pattern.
- Track upstream changes in `Mathlib`, `VCV-io`, `CompPoly`, and `hax`; surface breaking changes via the existing `update.yml` Dependabot-style workflow.

## Cross-cutting themes

These are not milestones — they run continuously alongside M1–M4.

### General theory

- Zero-knowledge for IORs and their compositions.
- Rewinding-based knowledge soundness.
- The Algebraic Group Model (AGM).
- Mechanized adversary runtime / concrete-security accounting.
- Probabilistic program-logic support via Bluebell (in our fork of [iris-lean](https://github.com/Verified-zkEVM/iris-lean)).

### Supporting math (`Starlib/Data/`)

- **Computable univariate polynomials** (`Starlib/Data/Polynomial/`): an `Array`-backed `UniPoly` quotiented by zero-padding, isomorphic as a semiring to `Polynomial`, with coefficient / evaluation representations on 2-adic roots of unity.
- **Computable multilinear polynomials** (`Starlib/Data/MvPolynomial/`): an `Array`-backed `MlPoly` with both coefficient and hypercube-evaluation representations, plus an isomorphism with `MvPolynomial` restricted to individual degree ≤ 1.
- **Interpolation** (`Starlib/Data/MvPolynomial/Interpolation.lean`): multivariate interpolation on `n`-dimensional grids; specialize to multilinear extension over rings (needed for Binius).
- **Coding theory** (`Starlib/Data/CodingTheory/`): linear codes, Reed–Solomon, proximity-gap and interleaved-distance results up to one-third of the unique decoding distance.
- **Binary tower fields** (`Starlib/Data/Field/`): iterated quadratic extensions (Wiedemann), `BitVec`-backed elements, efficient operations per the Binius paper.
- **Large scalar fields** for elliptic curves — low priority; coordinate with [`FFaCiL`](https://github.com/argumentcomputer/FFaCiL.lean/tree/main) rather than reinventing.

### Tooling and developer experience

- Keep `./scripts/validate.sh` the canonical local pre-PR check, mirroring CI.
- Reduce the cold-build time on CI (currently ~24 min for `CI`, ~80 min for the docs deploy when caches are cold).
- Iterate on the build-timing report under `.github/workflows/build-timing-report.yml` so PRs surface regressions early.
- Improve `doc-gen4` output ergonomics and keep the blueprint links current.

### Knowledge base and citations

- Continue promoting paper notes into `docs/kb/papers/` whenever a Lean module cites a new reference.
- Use `docs/kb/audits/` for "paper-to-Lean" matrices that show which lemmas have machine-checked counterparts.

## Stretch goals

These are valuable but currently out of scope until the milestones above stabilize.

- **The PCP theorem**: original (sum-check + multivariate low-degree tests + proof composition) and the quasilinear-length variant of Ben-Sasson & Sudan, both expressible inside the IOR framework.
- **Concrete-security calculator**: a Lean-callable tool that, given a composition of IORs with named parameters, produces a concrete soundness bound and recommended parameter set.
- **Cross-prover compatibility tests**: take a `starlib` Sum-Check transcript and verify it with a third-party Rust implementation (and vice versa), as a sanity check for the extracted bridge.

## How to take something on

1. Pick an item that matches your interest and scan the linked module / blueprint section.
2. Open an issue using the **Formalization request** template under [`.github/ISSUE_TEMPLATE/`](.github/ISSUE_TEMPLATE/formalization_request.yml) so the design is visible.
3. For non-trivial work, draft a blueprint entry under `blueprint/src/` first — this is how the project keeps Lean code and design rationale aligned (see [`CONTRIBUTING.md`](CONTRIBUTING.md) for the blueprint workflow).
4. Run `./scripts/validate.sh` locally before pushing; CI mirrors it.

If you spot an item that should be added, removed, or re-prioritized in this roadmap, just open a PR editing this file — that is the lowest-friction signal of changing priorities.
