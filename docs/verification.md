# Verifying audit reports

How a verifier decides which audit reports in the [identity repository](https://github.com/daml-community/dpm-identity) apply to a DAR, and what they say about it. [`dpm-audit-tool`](https://github.com/daml-community/dpm-audit-tool) implements these rules.

The format of a report is versioned, and each version has its own specification, such as [`audit-report-1.0.md`](audit-report-1.0.md). These rules are not part of a version: they describe how reports are used together with the identity repository, and apply to every version.

## The reports of a DAR

The reports of a DAR are the reports whose `dar-hash` is the SHA-256 of the DAR, wherever they are under `audits/dars/`. A report is about one DAR only, and not about the DARs it depends on.

## Reading the identity repository

The identity repository has this layout:

```
identities/
    <identity>/
        meta.json
        <FINGERPRINT>/
            key.asc
            revoke.json          only when the identity is revoked
audits/
    dars/
        <hex>/
            <name>.json
            <name>.json.sig
            <name>.revoke.json       only when the report is revoked
            <name>.revoke.json.sig
```

- A key directory is named by the fingerprint of the primary key in its `key.asc`, in uppercase hexadecimal, and `key.asc` holds exactly one primary key.
- An identity has at most one active key: one key directory without a `revoke.json`.
- Every report and audit revocation has its detached signature next to it.

A verifier reads the whole repository, and refuses it if any file doesn't follow these rules or the format of its document, or if any signature isn't a good signature by the right key. It doesn't skip such a file, because a file it can't read could be a report or a revocation that changes the result.

## Checking a report

A report is valid when all of these hold:

1. It is valid against the schema for its `version`. A verifier refuses a version it doesn't know.
2. The key at `identities/<auditor>/<auditor-fingerprint>/key.asc` exists. A verifier doesn't look for the fingerprint under other identities.
3. Its detached signature is one OpenPGP signature, by that key or one of its subkeys, over the exact bytes of the report.
4. The key hadn't expired when the report was signed. A signature made before the key expired stays good after it expires.
5. The report isn't revoked, and its auditor's identity isn't revoked (see below).

A report that fails check 1, 2 or 3 makes the repository unreadable, as above. A report that fails check 4 or 5 is only invalid itself.

For check 4, the time of the signature is the time stored in the signature, which the signer sets. A verifier relies on the identity repository to accept a report only when it is signed with the auditor's current key, so that a key that has expired can't add a report with an earlier date. In [dpm-identity](https://github.com/daml-community/dpm-identity), a required CI check enforces this on every pull request to `master`: the key must be registered without a `revoke.json`, and neither it nor the subkey that made the signature may have expired when the check runs. The [README](https://github.com/daml-community/dpm-identity/blob/af4e0128af3a02e6b0eecb2785bccc7fb0af7812/README.md#audits-are-signed-with-current-keys) describes the check.

`gpgv` accepts a signature by a key that has since expired, and exits with 0. Its status output tells the two cases apart: `GOODSIG` for a key that hasn't expired, and `EXPKEYSIG` for one that has, with the time of the signature in `VALIDSIG` and the expiry in `KEYEXPIRED`:

```sh
gpg --dearmor < identities/<auditor>/<auditor-fingerprint>/key.asc > auditor.gpg
gpgv --status-fd 1 --keyring ./auditor.gpg <report>.json.sig <report>.json
```

## Revocations

### Revoking a report

An auditor withdraws one of its reports with an audit revocation next to it, `<name>.revoke.json`, and its signature:

```json
{
  "audit-id": "5e4a3c2b-1d0e-4f9a-8b7c-6a5d4e3f2c1b",
  "revoked-at": "2026-12-01T12:00:00Z",
  "reason": "The audit covered the wrong commit."
}
```

- `audit-id` must be the `audit-id` of `<name>.json`. Otherwise the repository is refused.
- The revocation must be signed by the key of the report. It counts also when it was signed after that key expired, because it only takes trust away.
- A valid revocation makes the report invalid, whatever its `reason`, which can be empty.

An auditor that audits the same DAR again revokes its earlier report, so that only its new decision counts.

### Revoking an identity

A `revoke.json` in a key directory revokes the whole identity:

```json
{
  "reason": "compromised",
  "revoked-at": "2026-12-01T12:00:00Z",
  "note": ""
}
```

- `reason` is `compromised`, when control of the key was lost, or `malicious`, when the holder of the key acts in bad faith. Any other reason makes the repository unreadable.
- Either way, every report of the identity is invalid, whichever of its keys signed it, and whenever it was signed.
- `revoked-at` and `note` are for people to read. A verifier doesn't use them.

Replacing a key that is still trusted, a key rotation, is not a revocation. These rules don't cover key rotation yet.

## The result for a DAR

From its valid reports, a DAR:

- **failed** when any valid report has the decision `failed`, also when a valid report of another auditor passed;
- otherwise **passed** when a valid report has the decision `passed`;
- otherwise has **no valid report**: it has no reports, or none of them is valid.

A report that isn't valid doesn't count either way.

## What a verifier trusts

A verifier reads the checkout of the identity repository that it's given. It doesn't check the repository's history against its [gittuf](https://gittuf.dev) policy.

## License

Copyright 2026 Obsidian Systems

Licensed under the [Apache License, Version 2.0](../LICENSE).
