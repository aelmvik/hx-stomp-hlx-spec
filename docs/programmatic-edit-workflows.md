# Programmatic Edit Workflows

This document defines a tooling-agnostic workflow for generating or modifying HX Stomp `.hlx` patches in code.

## Canonical Flow

1. Parse input JSON.
2. Validate structure against [`schema/hlx.schema.json`](../schema/hlx.schema.json).
3. Build an in-memory index of available paths:
   - `data.tone.dspN.*`
   - `data.tone.snapshotN.*`
   - `data.tone.controller.*`
   - `data.tone.footswitch.*`
4. Apply deterministic mutations.
5. Validate invariants and references.
6. Serialize and write output.

## Mutation Classes

### 1) Upsert Block

Target:
- `data.tone.dspN.blockM` (or other DSP entry key)

Rules:
- Set `@model` to canonical model ID.
- Set structural attributes (`@path`, `@position`, `@type`) explicitly when needed.
- Initialize only required/known keys; preserve unknown existing keys.

### 2) Set Parameter

Target:
- `data.tone.dspN.blockM.<Parameter>`

Rules:
- Confirm model exists.
- Confirm parameter key is valid for model when known from reference.
- Apply value with type safety.

### 3) Set Snapshot Bypass

Target:
- `data.tone.snapshotN.blocks.dspN.blockM = true|false`

Rules:
- Block reference must exist.
- Keep snapshot map keys aligned with actual block keys.

### 4) Set Controller Assignment

Targets:
- Base assignment: `data.tone.controller.dspN.blockM.<Parameter>`
- Snapshot value: `data.tone.snapshotN.controllers.dspN.blockM.<Parameter>.@value`

Rules:
- Base assignment should exist before snapshot override values.
- Keep controller keys synchronized across snapshots.

## Invariant Checks Before Write

- `@cab` references resolve to existing `cabN` in same DSP section.
- Snapshot block references point to existing DSP entries.
- Snapshot controller references point to existing base controller assignments.
- Unknown fields remain untouched.

## Failure Modes and Handling

- Unknown model ID:
  - Prefer hard error in strict mode.
  - Optional soft warning mode for pass-through tools.

- Unknown parameter key for known model:
  - Treat as warning or error based on strictness policy.

- Broken references (`@cab`, snapshot/controller path mismatch):
  - Hard error before write.

## Recommended Output Contract

For each write operation in your own tooling, emit:
- Input file identifier
- Mutation summary (block/param/snapshot/controller changes)
- Validation results
- Final output path

This improves reproducibility and makes downstream debugging practical.
