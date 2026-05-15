# Polishchuk-Spielman Lineage

This page is the KB hub for the Polishchuk-Spielman lemma and its source lineage in Starlib.

## Scope

Use this page when a task is about:

- the Polishchuk-Spielman lemma itself;
- the difference between the original and corrected statement;
- the Reed-Solomon decoding context that motivates the lemma;
- finding the right Starlib files for the supporting algebra.

## Core References

- [`../papers/PS94.md`](../papers/PS94.md) - original historical source lineage.
- [`../papers/Spi95.md`](../papers/Spi95.md) - thesis/book source in the same original lineage.
- [`../papers/BCIKS20.md`](../papers/BCIKS20.md) - corrected statement lineage used by Starlib.

## Main Starlib Touchpoints

- [`../../../Starlib/Data/CodingTheory/PolishchukSpielman/PolishchukSpielman.lean`](../../../Starlib/Data/CodingTheory/PolishchukSpielman/PolishchukSpielman.lean)
  - final theorem statement and provenance note.
- [`../../../Starlib/Data/CodingTheory/PolishchukSpielman/Degrees.lean`](../../../Starlib/Data/CodingTheory/PolishchukSpielman/Degrees.lean)
  - degree and evaluation lemmas.
- [`../../../Starlib/Data/CodingTheory/PolishchukSpielman/Resultant.lean`](../../../Starlib/Data/CodingTheory/PolishchukSpielman/Resultant.lean)
  - resultant and Sylvester-matrix support.
- [`../../../Starlib/Data/CodingTheory/PolishchukSpielman/Existence.lean`](../../../Starlib/Data/CodingTheory/PolishchukSpielman/Existence.lean)
  - existence and cancellation lemmas.

## Notes

- Starlib follows the corrected statement path rather than the original flawed version.
- This is a good review entry point when a PR touches the `PolishchukSpielman` subtree.
