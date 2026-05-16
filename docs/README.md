# Documentation Index

This directory holds project documentation aimed at humans and AI agents working on starlib. The deployed site at <https://nktkt.github.io/starlib/> renders the API docs and the LaTeX blueprint; the Markdown under `docs/` is the source for the prose and conventions that aren't auto-generated.

## Start Here

- [`getting-started.md`](getting-started.md) — fresh-clone walkthrough, prerequisites, and the routine validation playbook.
- [`FORK.md`](FORK.md) — relationship to upstream [ArkLib](https://github.com/Verified-zkEVM/ArkLib) and the rename inventory.

## Repository Conventions (`wiki/`)

Operational guidance for contributors and automation. See [`wiki/README.md`](wiki/README.md) for the hub.

- [`wiki/quickstart.md`](wiki/quickstart.md) — commands and validation per change type.
- [`wiki/repo-map.md`](wiki/repo-map.md) — where to edit and how subtrees relate.
- [`wiki/generated-files.md`](wiki/generated-files.md) — derived outputs and their sources of truth.
- [`wiki/blueprint-and-citations.md`](wiki/blueprint-and-citations.md) — blueprint workflow, references, citation keys.
- [`wiki/knowledge-base.md`](wiki/knowledge-base.md) — when to use `docs/kb/` and how it relates to the wiki.

## Reusable Workflows (`skills/`)

Cross-cutting workflows that are not tied to one repo area. See [`skills/README.md`](skills/README.md).

- [`skills/fix-lean-warnings.md`](skills/fix-lean-warnings.md) — recipe for cleaning up Lean warnings without breaking proofs.

## Knowledge Base (`kb/`)

Long-form paper notes, audits, and concept pages used by the blueprint and active formalizations. See [`kb/README.md`](kb/README.md) for the hub and maintenance rules.

- [`kb/papers/`](kb/papers/) — per-paper summaries and bibliography entries.
- [`kb/audits/`](kb/audits/) — formalization-vs-paper audits (e.g. open-problems matrix).
- [`kb/concepts/`](kb/concepts/) — cross-paper concept pages (e.g. Reed–Solomon proximity).
- [`kb/sources/`](kb/sources/) — machine-readable source metadata.

## Canonical Root-Level Docs

These live at the repo root and are not duplicated here:

- [`../README.md`](../README.md) — project overview, badges, and entry points.
- [`../CHANGELOG.md`](../CHANGELOG.md) — release notes and rebrand history.
- [`../CONTRIBUTING.md`](../CONTRIBUTING.md) — style, naming, docstrings, citation rules.
- [`../ROADMAP.md`](../ROADMAP.md) — planned directions.
- [`../BACKGROUND.md`](../BACKGROUND.md) — bibliographic background for the SNARK theory.
- [`../AGENTS.md`](../AGENTS.md) — guidance for AI / automation agents (mirrored by `CLAUDE.md` symlink).
