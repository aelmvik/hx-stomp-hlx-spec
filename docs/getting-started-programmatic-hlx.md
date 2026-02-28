# Getting Started: Programmatic HLX

This guide is for developers building their own HX Stomp `.hlx` editors, transformers, validators, or conversion tools.

## Core Inputs

- [`schema/hlx.schema.json`](../schema/hlx.schema.json): structural JSON schema
- [`reference/hlx_model_catalog.json`](../reference/hlx_model_catalog.json): model-level index
- [`reference/hlx_parameter_index.json`](../reference/hlx_parameter_index.json): parameter-level index
- [`docs/hlx-format-spec.md`](hlx-format-spec.md): format and invariants
- [`docs/programmatic-edit-workflows.md`](programmatic-edit-workflows.md): recommended mutation flow

## Baseline Workflow

1. Load `.hlx` as JSON while preserving unknown fields.
2. Validate structure against `schema/hlx.schema.json`.
3. Resolve target paths in `data.tone.dspN` and snapshot/controller sections.
4. Apply deterministic mutations (`@model`, params, bypass, routing, assignments).
5. Recheck cross-references (for example `@cab -> cabN`).
6. Revalidate schema + invariants.
7. Serialize JSON and write `.hlx` output.

## Minimum Engineering Rules

- Preserve unknown keys and unknown sections during read/edit/write.
- Treat `@model` IDs as canonical references, not display labels.
- Keep `dspN`, `snapshotN`, and assignment maps internally consistent.
- Fail fast on unresolved references or malformed paths.

## What This Repository Does Not Provide

- No reference implementation generator
- No planning engine
- No official firmware-complete model list guarantee

Use this repository as spec/reference input for your own implementation stack.
