# CSDB Specification

> **Start here:** Project-wide information, planning, and community resources live in the [main CSDB repository](https://github.com/csvdatabase/csdb).

## Introduction

This repository contains the official CSDB specification, defining how schemas and relational CSV data are structured and stored together in a single human-readable text file.

[Read the CSDB specification](specification/README.md).

## Development

The specification is written in Markdown and has no build step. Edit the relevant file in `specification/` and keep terminology and examples consistent across all chapters.

## Branches and documentation

`bash scripts/upsert-branch.sh v1` creates or updates and pushes a major branch. Documentation clones this repo during build and renders `specification/` from the exact matching branch (`main` → `main`, `v1` → `v1`).

`.github/workflows/rebuild-docs.yml` triggers the matching documentation build on every push to `main` or `v<number>`. Set `DOCS_WORKFLOW_TOKEN` to a token with Actions write access to `csvdatabase/documentation`. The matching documentation branch must already contain its `ci.yml` workflow.

## Releasing

See [Releasing](RELEASING.md) for the standard release commands and version checks.
