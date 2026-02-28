# Glossary and Known Unknowns

## Glossary

- `HLX`: Line 6 preset file format represented as JSON.
- `dspN`: Signal processor section (`dsp0`, `dsp1`, or broader `dsp\\d+` profiles).
- `blockN`: Processing block entry (for example `block0`, `block1`).
- `cabN`: Cabinet object entry referenced by `@cab`.
- `@model`: Canonical model identifier.
- `@path`: Routing path indicator observed on many blocks.
- `@position`: Block position/routing order metadata.
- `snapshotN`: Snapshot object containing bypass/controller state.
- `footswitch`: Assignment map for switch-related metadata.
- `controller`: Assignment map for expression/controller ranges and behavior.

## Confidence Model

- High confidence:
  - Structural shape in `schema/hlx.schema.json`
  - Common path patterns under `data.tone.*`
  - Presence and role of model/parameter index artifacts

- Medium confidence:
  - Semantic interpretation of some metadata fields
  - Sparse structures like `commandInstN` details

- Unknown/incomplete:
  - Full firmware-wide parameter domains
  - Exhaustive enum meaning for all numeric metadata values

## Known Unknowns

1. Some `@...` numeric fields are observable but not fully semantically decoded.
2. Command center structures are underrepresented in available evidence.
3. Firmware-specific expansions may introduce valid keys not present in this corpus.

## Safe Defaults for Tool Builders

1. Preserve unknown keys and unknown sections.
2. Validate references and structural integrity before write.
3. Separate strict mode (fail on unknowns) from compatibility mode (warn and preserve).
4. Treat reference artifacts as strong guidance, not absolute firmware-complete truth.
