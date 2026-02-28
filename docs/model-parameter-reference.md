# Model and Parameter Reference Guide

Primary artifacts:
- [`reference/hlx_model_catalog.json`](../reference/hlx_model_catalog.json)
- [`reference/hlx_parameter_index.json`](../reference/hlx_parameter_index.json)

These files are machine-readable indexes intended for programmatic lookup and validation support.

## `hlx_model_catalog.json`

Purpose:
- Lookup by model ID (`@model`)
- Inspect model status (`observed-only`, `viewer-only`, `observed+viewer`)
- Discover observed parameter and attribute key sets per model

Useful fields:
- `summary.counts.*`: coverage counts
- `models[].model_id`: canonical model identifier
- `models[].viewer_name`: human label, when available
- `models[].viewer_type`: category/type label, when available
- `models[].parameter_keys`: observed parameter keys
- `models[].attribute_keys`: observed metadata keys (for example `@path`, `@position`)

## `hlx_parameter_index.json`

Purpose:
- Lookup a parameter key and find which models use it
- Identify display labels where available

Useful fields:
- `parameters[].parameter`: canonical key used in block objects
- `parameters[].display_label`: optional human label
- `parameters[].models`: model IDs that use this key
- `parameters[].usage_count`: observed frequency

## Recommended Usage Patterns

1. Validate `@model` exists in the model catalog before applying edits.
2. Validate parameter keys against model-specific `parameter_keys`.
3. Treat missing entries as "unknown to this corpus," not necessarily invalid firmware state.
4. Prefer additive fallback behavior for unknown models/parameters when preserving files.

## Guarantees and Non-Guarantees

Guaranteed by repo policy:
- JSON artifacts are parseable and versioned.
- Fields documented in this file remain stable unless a documented breaking change is made.

Not guaranteed:
- Complete firmware coverage of all possible models/parameters.
- Semantic meaning for every numeric enum code.
