# Versioning Policy

This repository uses semantic versioning for its published docs/spec package.

## Version Scope

The version applies to:
- Documentation in `docs/`
- Schema in `schema/`
- Reference artifacts in `reference/`

## SemVer Rules

- Major (`X.0.0`):
  - Breaking schema/reference changes
  - Field removals or renames in machine-readable artifacts
  - Contract changes that require consumer code changes

- Minor (`0.X.0`):
  - Backward-compatible additions
  - New optional fields, new docs sections, additive references

- Patch (`0.0.X`):
  - Clarifications, typo fixes, non-contract wording updates
  - Metadata fixes with no interface impact

## Breaking Change Examples

- Removing `models[].parameter_keys` from `hlx_model_catalog.json`
- Renaming top-level keys in `hlx_parameter_index.json`
- Tightening schema in a way that invalidates previously valid observed files

## Release Checklist

1. Confirm JSON artifacts parse.
2. Confirm all internal docs links resolve.
3. Update changelog/release notes with explicit compatibility impact.
4. Bump version according to rules above.
