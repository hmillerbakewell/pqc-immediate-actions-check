# CycloneDX inventory (optional output)

Write `.pqm/inventory.cdx.json` only when the user wants a CBOM (cryptographic bill of materials) or wants to
merge another tool's CycloneDX output (e.g. cdxgen or syft) with this run's findings.

Use CycloneDX 1.7 (`"specVersion": "1.7"`).

| What | Where it goes |
|---|---|
| Systems (apps, databases, storage, gateways) | `services[]` |
| Crypto (protocols, algorithms, certificates, keys) | `components[]` with `"type": "cryptographic-asset"` and `cryptoProperties.assetType` of `protocol`, `algorithm`, `certificate` or `related-crypto-material`. Never include key values. |
| Connections | `services[].data[]` with `flow`, `source`/`destination` and `classification` (required by the schema; use the data's sensitivity if known, otherwise `"unclassified (to fill in)"`) |
| What uses what | `dependencies[]` |
| File and line | `evidence.occurrences[]` (`location`, `line`) |
| Where each value came from | property `pqm:source:<attribute>` with the Source wording from `references/report.md` |
| Lookups from `lookups.jsonl` | `citations[]` (JSON pointer to the field, `timestamp`, `attributedTo`, `note` with the URL) |

Leave `nistQuantumSecurityLevel` unset: the advisory distinguishes algorithms on grounds other than quantum
security, and the field would hide that.

Use names from CycloneDX's own lists, e.g. `algorithmFamily` is `RSASSA-PKCS1` or `RSASSA-PSS`, not `RSA`, and
`ellipticCurve` is `nist/P-256` or `other/Curve25519`. Validate the file against the published 1.7 schema
(`bom-1.7.schema.json` with `cryptography-defs.schema.json`, `spdx.schema.json` and `jsf-0.82.schema.json`, from
github.com/CycloneDX/specification) before saving, and fix any errors.
