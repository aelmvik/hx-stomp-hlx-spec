# HLX Format Spec (Observed HX Stomp Profile)

This document describes the practical `.hlx` structure used by this repository's artifacts. It is evidence-driven and intentionally conservative.

Normative structural source: [`schema/hlx.schema.json`](../schema/hlx.schema.json)

## Top-Level Shape

Observed required keys:
- `version` (integer)
- `schema` (string)
- `meta` (object)
- `data` (object)

Within `data`, observed required keys:
- `device` (integer)
- `device_version` (integer)
- `meta` (object)
- `tone` (object)

## Tone Structure

Common sections:
- `dsp0`, `dsp1`
- `global`, `variax`
- `snapshot0`, `snapshot1`, `snapshot2`

Observed optional sections:
- `footswitch`
- `controller`
- `commandInstN` (sparse in observed corpus)

Compatibility note:
- The schema also supports pattern-based `dspN` and `snapshotN` keys for broader device families.

## DSP Entries

`data.tone.dspN` is an object map keyed by entry ID, not an array.

Observed entry IDs:
- `block0` ... `block7`
- `cab0`, `cab1`
- `inputA`, `inputB`
- `split`, `join`
- `outputA`, `outputB`

Block entries contain:
- Attributes (for example `@model`, `@path`, `@position`, `@type`)
- Parameter keys (model-specific fields like `Drive`, `Mix`, `Time`, and others)

## Snapshot and Assignment Shape

Snapshots:
- `snapshotN.blocks.dspN.blockM = boolean` bypass state
- `snapshotN.controllers` contains per-snapshot controller values

Controller assignments:
- Base assignment path: `tone.controller.dspN.blockM.<Parameter>`
- Snapshot override path: `snapshotN.controllers.dspN.blockM.<Parameter>.@value`

Footswitch assignments:
- Stored under `tone.footswitch.dspN.blockM` with `@fs_*` metadata

## High-Value Invariants

- If `blockM.@cab` is set, the referenced `cabN` should exist in the same `dspN`.
- Snapshot controller keys should match base controller assignment keys.
- Snapshot block bypass maps should only reference existing block IDs.
- Unknown keys should be preserved through round trips.

## Unknowns and Evidence Boundaries

- Numeric enum semantics for many `@...` fields are incomplete.
- Full command center coverage is sparse in observed data.
- Per-model parameter domains are incomplete unless directly observed.

See [`docs/glossary-and-known-unknowns.md`](glossary-and-known-unknowns.md) for details.
