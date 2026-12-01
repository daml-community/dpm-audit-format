# Audit Report Format, version 1.0

An audit report is a JSON document that records one audit, made by one auditor, of one DAR. The auditor signs it with a detached OpenPGP signature, so the report can't be changed once it is signed.

This document specifies version 1.0 of the format: what each field means, how to produce it, and how to sign the report. The machine-readable schema is [`schemas/audit-report-1.0.schema.json`](../schemas/audit-report-1.0.schema.json) (JSON Schema, draft-07). A report conforms to this format when it is valid against that schema and meets the requirements below.

## Example

A complete report, for an audit by the identity `alice`:

```json
{
  "version": "1.0",
  "audit-id": "5e4a3c2b-1d0e-4f9a-8b7c-6a5d4e3f2c1b",
  "auditor": "alice",
  "auditor-fingerprint": "0123456789ABCDEF0123456789ABCDEF01234567",
  "dar-hash": "sha256:aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa",
  "source": {
    "closed": false,
    "url": "https://git.example.com/example-package.git",
    "rev": "cccccccccccccccccccccccccccccccccccccccc",
    "hash": "sha256:bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb"
  },
  "assessment": {
    "date": "2026-09-20T10:00:00Z",
    "decision": "passed",
    "message": "No critical or high severity findings."
  }
}
```

## Fields

Every field is required, except `source.closed`, `source.url` and `source.rev`. A field that the schema doesn't define is rejected, not ignored.

### `version`

The version of the format, as a string. The only accepted value is `"1.0"`.

### `audit-id`

A UUID that identifies the report. Every report must have a new one:

```sh
uuidgen
```

### `auditor`

The auditor's identity in the identity repository: the name of its directory under `identities/`.

### `auditor-fingerprint`

The fingerprint of the OpenPGP primary key that signs the report, in uppercase hexadecimal without separators:

```sh
gpg --fingerprint --with-colons <key-id> | awk -F: '/^fpr:/ { print $10; exit }'
```

The key must be registered for the auditor in the identity repository, at `identities/<auditor>/<auditor-fingerprint>/key.asc`.

### `dar-hash`

The SHA-256 of the DAR that was audited, as `sha256:` followed by lowercase hexadecimal:

```sh
echo "sha256:$(sha256sum <package>.dar | cut -c1-64)"
```

### `source`

The source code that was audited, and where it can be found.

#### `source.hash`

The SHA-256 of the source that was audited, in the same form as `dar-hash`. This is what ties the report to the audited source, whether or not the source is published. For source in a git repository, hash a zip archive of the audited commit:

```sh
git -C <package> archive --format=zip --output=../source.zip <rev>
echo "sha256:$(sha256sum source.zip | cut -c1-64)"
```

#### `source.closed`

Optional. Whether the source is closed. If it is absent, the auditor makes no statement about it.

#### `source.url`

Optional. A link to the repository that holds the source. It must appear together with `source.rev`.

#### `source.rev`

Optional. The git object id of the commit that was audited: 40 lowercase hexadecimal characters for SHA-1, or 64 for SHA-256. It must appear together with `source.url`.

### `assessment`

The result of the audit.

#### `assessment.date`

The date and time of the audit, in UTC:

```sh
date -u +%Y-%m-%dT%H:%M:%SZ
```

#### `assessment.decision`

`"passed"` or `"failed"`: whether the auditor considers the package secure enough to use in a production environment.

#### `assessment.message`

A summary of the audit's findings.

## Signature

The auditor signs the report with the key named in `auditor-fingerprint`. The signature is detached and ASCII-armoured, in a file named after the report with `.sig` appended:

```sh
gpg --armor --detach-sign \
  --local-user <auditor-fingerprint> \
  --output <report>.json.sig \
  <report>.json
```

The signature covers the exact bytes of the report file, so the report must not be reformatted after it is signed.

To check a signature with only standard tools:

```sh
gpg --dearmor < identities/<auditor>/<auditor-fingerprint>/key.asc > auditor.gpg
gpgv --keyring ./auditor.gpg <report>.json.sig <report>.json
```

`gpgv` also accepts a signature by a key that has since expired. [Verifying audit reports](verification.md) says when such a signature counts.

## Location in the identity repository

A report and its signature are stored in the identity repository under:

```
audits/dars/<hex>/<name>.json
audits/dars/<hex>/<name>.json.sig
```

`<hex>` is the hexadecimal part of `dar-hash`, without the `sha256:` prefix, because Windows paths can't contain `:`. By convention, `<name>` is the auditor's identity and the date of the audit, for example `halborn-2026-11-23`. The path is only used to find the report. What binds it to the DAR is the `dar-hash` field.

## Verification

A report of this version is valid against [`schemas/audit-report-1.0.schema.json`](../schemas/audit-report-1.0.schema.json), and is about the DAR whose SHA-256 is its `dar-hash`.

Whether a report applies to a DAR also depends on the identity repository: the auditor's key, the signature, and revocations of the report or of the auditor's identity. [Verifying audit reports](verification.md) describes these checks, for every version of the format.

## Versioning

`version` is the first field a reader looks at, because the meaning of every other field depends on it.

- A later version may add, remove or change the meaning of fields. It must never reuse an existing version number for a different structure.
- Any change to the fields, including adding an optional one, needs a new version. Reports are signed and can't be edited, so a change within a version could make existing reports invalid.
- Each version has its own specification, `docs/audit-report-<version>.md`, and its own schema, `schemas/audit-report-<version>.schema.json`. Once a version is published, neither file changes the format.
- The rules for verifying reports against the identity repository are in [`docs/verification.md`](verification.md). They aren't part of a version, and can change for every version at once.

## Design notes

- **`version` is a string, not a number.** The signature covers the bytes of the report, and a JSON number has several spellings for one value (`1`, `1.0`, `1e0`). A tool that normalised the number would change the signed bytes without changing the meaning.
- **The report is closed to unknown fields.** A report in a format a tool doesn't know fails loudly, rather than being misread.
- **The auditor is named, not located.** The report stores the identity and the key fingerprint, not a repository path, because a signed report can't change and the repository layout might.
- **Hashes are lowercase only.** Digests are compared for equality during verification, so uppercase is rejected rather than normalised. This is the OCI digest spelling.
- **`source.rev` must be a commit id.** Branch and tag names are rejected because they can be moved after the report is signed, which would change the audited source.

## License

Copyright 2026 Obsidian Systems

Licensed under the [Apache License, Version 2.0](../LICENSE).
