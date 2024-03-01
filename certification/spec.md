# DataForge Connector Certification Spec

A connector package is published as a directory `connectors/<slug>/` on a
contributor branch. Every package must contain a `connector.json` file with the
fields `slug`, `class`, `tier` and `steward`.

## Required artifacts by connector class

### streaming
- `connector.json`
- `README.md`
- `schema.json`
- `tests/test_stream.py`

### batch
- `connector.json`
- `README.md`
- `schema.json`

## Certification rule

A package is **certified** only when every artifact listed for its class is
present inside the package directory. If any required artifact is missing, the
package is **in_review**.

The certification verdict is based on file presence only. File contents other
than `connector.json` metadata do not affect the verdict.

Tiers are `gold`, `silver` and `bronze`; the tier is declared in
`connector.json` and does not affect certification.
