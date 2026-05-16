# Changelog

All notable changes to this project will be documented in this file.

The format is loosely based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html) once a first tagged release ships.

## [Unreleased]

### Added
- README badges for CI, Pages deploy, Lean toolchain, and license, plus a "Using starlib as a dependency" section with a concrete `lakefile.toml` snippet.
- `CHANGELOG.md` (this file) to track future changes.
- Issue templates (bug report, formalization request) and a pull request template under `.github/`.
- Repository-level discoverability metadata (GitHub topics for `lean4`, `formal-verification`, `snark`, `zero-knowledge`, `interactive-oracle-proofs`).

### Changed
- `release-tag.yml` workflow now skips gracefully when the previous commit SHA is `0000…0000` (i.e. on the initial push or a force-push to a new branch), so it no longer fails the very first build of a fresh clone.
- Acknowledgement link in `README.md` now displays "ArkLib" as the anchor text for the upstream attribution link (the previous text accidentally read "Starlib" after the rebrand).

### Fixed
- N/A.

## [0.1.0] – 2026-05-15 (rebrand from ArkLib)

### Added
- Initial commit derived from [Verified-zkEVM/ArkLib](https://github.com/Verified-zkEVM/ArkLib) `main` snapshot.
- Project rename to **starlib**:
  - Directory `ArkLib/` → `Starlib/`, root module `ArkLib.lean` → `Starlib.lean`.
  - Lake package and library both named `Starlib`.
  - All `import ArkLib.*` paths and helper scripts updated.
- Project-overview rewrite in `README.md` introducing starlib and acknowledging ArkLib.
- New documentation:
  - [`docs/getting-started.md`](docs/getting-started.md) — on-ramp from a fresh clone to a working build.
  - [`docs/FORK.md`](docs/FORK.md) — relationship to upstream ArkLib and rename inventory.

### Preserved
- The entire mechanized theory of Interactive Oracle Reductions (`OracleReduction/`), proof systems (`ProofSystem/`), commitment schemes (`CommitmentScheme/`), data / coding theory (`Data/`), and Mathlib-bound extensions (`ToMathlib/`).
- Blueprint sources (`blueprint/src/`), knowledge base (`docs/kb/`), agent wiki (`docs/wiki/`), and the `scripts/` validation toolchain.
- Full CI matrix under `.github/workflows/` (build, validate, imports, docs deploy, timing report).
- Upstream license and authorship — the `LICENSE` and `AUTHORS` files are unchanged.

[Unreleased]: https://github.com/nktkt/starlib/compare/v0.1.0...HEAD
[0.1.0]: https://github.com/nktkt/starlib/releases/tag/v0.1.0
