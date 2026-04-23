# Examples

This directory shows what spec-driven development artifacts can look like in a real project layout.

## Included examples

### `single-feature/`
A minimal example of one feature-level spec supported by shared design docs.

Highlights:
- one feature = one spec
- spec stored under `docs/specs/`
- shared design docs stored under `docs/design/`
- the spec links to the relevant design documents

### `multi-feature/`
An example of splitting a broader request into multiple feature-level specs instead of combining everything into one oversized document.

Highlights:
- `docs/specs/index.md` gives the feature-set overview
- each feature has its own spec file
- dependencies are made explicit
- execution and review can stay bounded per feature

## Notes

These examples are illustrative. They are meant to show structure, scope, and style — not to act as universal templates for every codebase.
