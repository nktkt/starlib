# starlib

A Lean 4 library for formally verifying **succinct non-interactive arguments of knowledge** (SNARKs), with a focus on modular and composable specifications and security proofs.

This project is derived from [ArkLib](https://github.com/Verified-zkEVM/ArkLib) and continues development under a new name.

## Overview

`starlib` aims to formalize the information-theoretic core of modern SNARKs — **Interactive Oracle Reductions (IORs)** — and to provide:

- Executable specifications of proof-system protocols, built modularly via composition and lifting interfaces.
- Proofs of **completeness** and **round-by-round knowledge soundness** via generic theorems about composition and lifting.
- A pathway from IORs to non-interactive arguments via the **(interactive) BCS transform** and the **Fiat-Shamir transform** (duplex-sponge variant).

In the longer term, the goal is to verify functional equivalence between executable specifications and extracted code from production Rust implementations of the same protocols.

## Library Structure

The core is a mechanized theory of Interactive Oracle Reductions, located under `Starlib/OracleReduction/`:

1. An **IOR** (`OracleReduction` in the formalization) is an interactive protocol between a prover and a verifier that reduces a relation `R₁` on public statement and private witness to another relation `R₂`.
2. The verifier does not see prover messages in the clear, but can make oracle queries against a specified oracle interface (e.g. vector entries, polynomial evaluations).
3. IORs can be **sequentially composed** when relations are compatible (`R₁ ⇒ R₂`, `R₂ ⇒ R₃`) and can be **lifted** from a simple context into a larger virtual context. These operations let us construct protocols such as Plonk from sub-routines (zero-check, permutation check, quotienting) and derive end-to-end security from component security.
4. After specifying an IOR, we obtain a non-interactive argument via the BCS transform (replacing oracle messages with commitments plus opening arguments) followed by Fiat-Shamir.

Proof systems built on top of this theory live under `Starlib/ProofSystem/`, with commitment schemes under `Starlib/CommitmentScheme/`.

### Repository Layout

- `Starlib/Data/` — reusable mathematics, coding theory, polynomials, supporting definitions.
- `Starlib/OracleReduction/` — core IOR abstractions and security theory.
- `Starlib/ProofSystem/` — protocol formalizations built on the core.
- `Starlib/CommitmentScheme/` — commitments and opening arguments.
- `Starlib/ToMathlib/` — local extensions intended for upstreaming.
- `blueprint/` — design documents and bibliography.
- `scripts/` — repository utilities (build, lint, validation).

## Active Areas

Components currently under active development include:

- The Sum-Check Protocol
- Spartan
- Merkle Trees
- FRI and coding-theory prerequisites
- STIR and WHIR
- Binius

## Getting Started

Prerequisites: a working [Lean 4 / Lake](https://leanprover.github.io/) toolchain. See `lean-toolchain` for the pinned version.

```bash
# Fetch the Mathlib build cache (recommended on a cold clone)
lake exe cache get

# Build the project
lake build

# Run the convenience validation script
./scripts/validate.sh
```

Optional checks:

```bash
./scripts/validate.sh --lint    # Lean style linting
./scripts/validate.sh --docs    # Docstring / docs checks
./scripts/validate.sh --site    # Blueprint / site output
```

## Dependencies

- [Mathlib](https://github.com/leanprover-community/mathlib4) — Lean 4 mathematical library.
- [VCV-io](https://github.com/dtumad/VCV-io) — verified computation framework.

## License

See [`LICENSE`](./LICENSE) for license terms. Upstream attribution and authors are listed in [`AUTHORS`](./AUTHORS).

## Acknowledgements

`starlib` builds directly on the work of the [Starlib](https://github.com/Verified-zkEVM/ArkLib) project by the [verified-zkEVM](https://verified-zkevm.org/) effort. Many thanks to the original authors and contributors.
