---
kind: paper
bibkey: BCIKS20
title: "Proximity Gaps for Reed-Solomon Codes"
year: 2020
bib_source: blueprint/src/references.bib
canonical_url: https://eprint.iacr.org/2020/654
source_metadata: ../sources/BCIKS20/metadata.yml
status: seeded
related_concepts:
  - reed-solomon-proximity
related_modules:
  - Starlib/Data/CodingTheory/ProximityGap/Basic.lean
  - Starlib/Data/CodingTheory/ProximityGap/BCIKS20
  - Starlib/Data/Polynomial/RationalFunctions.lean
  - Starlib/Data/CodingTheory/GuruswamiSudan
---

# BCIKS20

## At A Glance

`BCIKS20` is the core reference for Starlib's current Reed-Solomon proximity-gap development.
It is the central paper behind the `Data/CodingTheory/ProximityGap` subtree and also appears in
supporting formalizations around list decoding, Guruswami-Sudan ingredients, and rational-function
machinery.

## What Starlib Uses From This Paper

- The main proximity-gap and correlated-agreement statements formalized under
  [`Starlib/Data/CodingTheory/ProximityGap/Basic.lean`](../../../Starlib/Data/CodingTheory/ProximityGap/Basic.lean)
  and the `BCIKS20/` subtree.
- Supporting list-decoding ingredients formalized under
  [`Starlib/Data/CodingTheory/ProximityGap/BCIKS20/ListDecoding/`](../../../Starlib/Data/CodingTheory/ProximityGap/BCIKS20/ListDecoding).
- Appendix-style rational-function infrastructure in
  [`Starlib/Data/Polynomial/RationalFunctions.lean`](../../../Starlib/Data/Polynomial/RationalFunctions.lean).

## Main Starlib Touchpoints

- [`Starlib/Data/CodingTheory/ProximityGap/Basic.lean`](../../../Starlib/Data/CodingTheory/ProximityGap/Basic.lean)
  defines the reusable proximity-gap and correlated-agreement interfaces.
- [`Starlib/Data/CodingTheory/ProximityGap/BCIKS20/ReedSolomonGap.lean`](../../../Starlib/Data/CodingTheory/ProximityGap/BCIKS20/ReedSolomonGap.lean)
  contains the Reed-Solomon gap theorem layer.
- [`Starlib/Data/CodingTheory/ProximityGap/BCIKS20/AffineLines/Main.lean`](../../../Starlib/Data/CodingTheory/ProximityGap/BCIKS20/AffineLines/Main.lean)
  and
  [`Starlib/Data/CodingTheory/ProximityGap/BCIKS20/AffineSpaces.lean`](../../../Starlib/Data/CodingTheory/ProximityGap/BCIKS20/AffineSpaces.lean)
  hold the main correlated-agreement directions.
- [`Starlib/ProofSystem/Stir/ProximityGap.lean`](../../../Starlib/ProofSystem/Stir/ProximityGap.lean)
  reuses this line of theory in protocol-level work.
- [`Starlib/ProofSystem/BatchedFri/Security.lean`](../../../Starlib/ProofSystem/BatchedFri/Security.lean)
  cites specific claims from the paper in a proof-system security context.

## Known Divergences From Starlib

- Starlib often packages the mathematics through reusable coding-theory abstractions rather than the
  exact paper statement shape.
- Some paper concepts are represented indirectly through general interfaces instead of a dedicated
  symbol matching the paper's notation.
- Some development branches tied to this paper still contain proof gaps or incomplete branches; see
  dedicated audit pages for exact status.

## Open Formalization Gaps

- Keep persistent theorem/status matrices in audit pages rather than overloading this landing page.
  The Appendix A rational-function layer is tracked in
  [`../audits/bciks20-appendix-a-rational-functions.md`](../audits/bciks20-appendix-a-rational-functions.md).
- Record when paper-level statements are only represented through more abstract Starlib interfaces.
- Revisit once the existing paper audit is migrated or mirrored under `docs/kb/audits/`.

## Source Access

- Source metadata: [`../sources/BCIKS20/metadata.yml`](../sources/BCIKS20/metadata.yml)
- Public reference: [`blueprint/src/references.bib`](../../../blueprint/src/references.bib)
