# dpm-audit-format

The format of the audit reports that auditors publish to the [identity repository](https://github.com/daml-community/dpm-identity). An audit report records one audit, by one auditor, of one Daml package (DAR), and is signed by the auditor.

[`dpm-audit-tool`](https://github.com/daml-community/dpm-audit-tool) verifies DARs against these reports.

## Versions

| Version | Specification | Schema |
| :-- | :-- | :-- |
| 1.0 | [`docs/audit-report-1.0.md`](docs/audit-report-1.0.md) | [`schemas/audit-report-1.0.schema.json`](schemas/audit-report-1.0.schema.json) |

Each version has its own specification and JSON Schema, and neither changes the format once that version is published. A report states its version in its `version` field.

[`docs/verification.md`](docs/verification.md) describes how a verifier checks reports against the identity repository: signatures, expired keys, revocations, and the result for a DAR. These rules apply to every version.

To check a report against the schema, with any JSON Schema (draft-07) validator, for example [`check-jsonschema`](https://github.com/python-jsonschema/check-jsonschema):

```sh
check-jsonschema --schemafile schemas/audit-report-1.0.schema.json report.json
```

## License

Copyright 2026 Obsidian Systems

Licensed under the [Apache License, Version 2.0](LICENSE).
