# HX Stomp HLX Programmatic Spec

Technical documentation and machine-readable references for people building their own HX Stomp `.hlx` tooling.

This repository is docs-only. It does not include preset generators, planners, validators, templates, or test harnesses.

## Start Here

- [Getting Started: Programmatic HLX](docs/getting-started-programmatic-hlx.md)
- [HLX Format Spec](docs/hlx-format-spec.md)
- [Programmatic Edit Workflows](docs/programmatic-edit-workflows.md)
- [Model and Parameter Reference Guide](docs/model-parameter-reference.md)
- [Glossary and Known Unknowns](docs/glossary-and-known-unknowns.md)

## Machine-Readable Artifacts

- [HLX JSON Schema](schema/hlx.schema.json)
- [Model Catalog](reference/hlx_model_catalog.json)
- [Parameter Index](reference/hlx_parameter_index.json)

## Repository Layout

- `docs/`: canonical human-readable documentation
- `schema/`: structural schema for `.hlx` objects
- `reference/`: generated indexes for models and parameter keys

## Scope

Included:
- Format and structure specification
- Programmatic mutation workflows and invariants
- Lookup references for model IDs and parameter keys

Not included:
- Preset generation pipeline code
- Runtime tooling or CLI
- Auto-generated preset outputs

## Versioning and Contributions

- [Versioning Policy](docs/VERSIONING.md)
- [Docs Contribution Guide](docs/CONTRIBUTING_DOCS.md)
- [Legal and Provenance Notes](docs/LEGAL_AND_PROVENANCE.md)
- [Project Disclaimer](DISCLAIMER.md)
- [Code of Conduct](CODE_OF_CONDUCT.md)
- [Security Policy](SECURITY.md)

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE).

## Legal Notes

- This project is unofficial and is not affiliated with, endorsed by, or sponsored by Line 6 or Yamaha Guitar Group.
- "Line 6" and "HX Stomp" are trademarks of their respective owners.
- This repository publishes original documentation and derived reference metadata only; it does not redistribute official firmware, manuals, binaries, or proprietary source code.
