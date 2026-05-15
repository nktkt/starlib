# Reed-Solomon Proximity

This page is the KB landing page for Reed-Solomon proximity, correlated agreement, and nearby
coding-theory machinery as formalized in Starlib.

## Core References

- [`../papers/BCIKS20.md`](../papers/BCIKS20.md) - proximity gaps and correlated agreement.
- [`../papers/ACFY24.md`](../papers/ACFY24.md) - WHIR context built on Reed-Solomon proximity.
- [`../papers/ACFY24stir.md`](../papers/ACFY24stir.md) - STIR protocol context built on the same
  surrounding coding-theory ecosystem.

## Main Starlib Touchpoints

- [`../../../Starlib/Data/CodingTheory/ProximityGap/Basic.lean`](../../../Starlib/Data/CodingTheory/ProximityGap/Basic.lean)
- [`../../../Starlib/Data/CodingTheory/ProximityGap/BCIKS20`](../../../Starlib/Data/CodingTheory/ProximityGap/BCIKS20)
- [`../../../Starlib/Data/CodingTheory/ReedSolomon.lean`](../../../Starlib/Data/CodingTheory/ReedSolomon.lean)
- [`../../../Starlib/ProofSystem/Whir`](../../../Starlib/ProofSystem/Whir)
- [`../../../Starlib/ProofSystem/Stir/ProximityGap.lean`](../../../Starlib/ProofSystem/Stir/ProximityGap.lean)

## Notes

- This is the right starting point for many paper-driven PRs in coding theory and WHIR/STIR.
- Deep theorem-by-theorem comparisons should live in audit pages rather than in this overview.
