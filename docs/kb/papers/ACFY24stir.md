---
kind: paper
bibkey: ACFY24stir
title: "STIR: Reed-Solomon proximity testing with fewer queries"
year: 2024
bib_source: blueprint/src/references.bib
source_metadata: ../sources/ACFY24stir/metadata.yml
status: seeded
related_concepts:
  - reed-solomon-proximity
related_modules:
  - Starlib/ProofSystem/Stir
  - Starlib/Data/CodingTheory/ListDecodability.lean
---

# ACFY24stir

## At A Glance

`ACFY24stir` is the current STIR reference cited across Starlib's `ProofSystem/Stir` subtree.
It is the main KB landing page for STIR-specific protocol work and its interaction with the
underlying Reed-Solomon proximity and list-decoding machinery.

## What Starlib Uses From This Paper

- Protocol-level context for the STIR formalization.
- STIR-specific theorem references in the `ProofSystem/Stir` subtree.
- Comparison context for list-decoding and Reed-Solomon proximity notions shared with WHIR and
  `BCIKS20`.

## Main Starlib Touchpoints

- [`Starlib/Data/CodingTheory/ListDecodability.lean`](../../../Starlib/Data/CodingTheory/ListDecodability.lean)
- [`Starlib/ProofSystem/Stir/Combine.lean`](../../../Starlib/ProofSystem/Stir/Combine.lean)
- [`Starlib/ProofSystem/Stir/MainThm.lean`](../../../Starlib/ProofSystem/Stir/MainThm.lean)
- [`Starlib/ProofSystem/Stir/OutOfDomSmpl.lean`](../../../Starlib/ProofSystem/Stir/OutOfDomSmpl.lean)
- [`Starlib/ProofSystem/Stir/ProximityGap.lean`](../../../Starlib/ProofSystem/Stir/ProximityGap.lean)

## Version Notes

- This page tracks the STIR conference-version key currently present in `references.bib`.
- Keep separate from WHIR-related keys even when the coding-theory prerequisites overlap.

## Known Divergences From Starlib

- Starlib expresses much of the reusable mathematics in shared coding-theory modules rather than in
  STIR-only files.
- As a result, not every paper notion will appear first in the `ProofSystem/Stir` subtree.

## Open Formalization Gaps

- Add a deeper audit page once STIR theorem coverage becomes a focused review target.

## Source Access

- Source metadata: [`../sources/ACFY24stir/metadata.yml`](../sources/ACFY24stir/metadata.yml)
- Public reference: [`blueprint/src/references.bib`](../../../blueprint/src/references.bib)
