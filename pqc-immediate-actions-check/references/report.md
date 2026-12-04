# Writing the report

The reader wants to follow the advisory in a hurry and isn't a security specialist. Every line should help
them decide what to change. If only a specialist would need something, leave it out or put it at the end.

## Style

- Plain words. No abbreviations or symbols to learn. Explain each technical term in brackets the first time,
  e.g. "TLS (the encryption on connections)", "key exchange (how the two ends agree a secret key)".
- Short. Tables only where they save reading.

## Sections, in this order

1. **Summary.** Three or four sentences: what was checked, the overall picture in status terms (e.g. "nothing
   the advisory names for replacement; 2 things to fix now; 3 things to plan"), and the first three things
   to do.
2. **Fix now.** Security problems that exist today, whatever the advisory says: connections that don't check
   certificates or hostnames, plain-text connections, secrets in the repo, config or reachable state, config
   that contradicts itself. Most urgent first.
3. **Plan: following the advisory.** Algorithms with a status other than "Approved long-term", TLS endpoints
   below 1.3, settings left on defaults, and available upgrades. Biggest effect for least effort first. Lead
   with any "Your provider already supports stronger protection; turn it on like this."
4. **Diagram** (Mermaid): systems grouped by platform or network; connections labelled with protocol and
   lowest TLS version; dashed where unknown; highlight systems holding something the advisory names.
5. **What we found, by action** (reference tables): Action 1 algorithms with status; Action 2 TLS endpoints;
   Actions 3–4 certificates, keys, code signing; Action 5 defaults and upgrade paths; Action 6 systems that
   can't be upgraded, kept separate from systems whose configuration is unknown.
6. **What this didn't cover:** what wasn't checked, and the limits: config is not what's running; code was
   searched, not read in full; a vendor default is what the docs say, not a test of the system.

## Each recommendation

- **What we found**, with file:line.
- **Why it matters here**, in one sentence about the consequence for this app.
- **What to do**: the exact change where the evidence supports one. If no safe change can be shown, name the
  specific thing to check instead. Never invent a fix.
- **Could it break anything**: e.g. old clients that only speak TLS 1.2.
- **Who controls it**: you (your code or config) or your provider (then: which setting, plan or support
  request).

For systems that can't be upgraded yet: restrict who can reach them, isolate them, plan a replacement, or ask
the provider for their post-quantum roadmap (the advisory's reference [6] lists questions to ask).

## Status of each algorithm

Put this explanation once, above the first status table:

> The advisory uses NSA's CNSA 2.0 and CNSA 1.0 lists (its Appendix) as its reference. CNSA is written for US
> national security systems; you aren't bound by it, but it is the migration path the advisory sets out.
> "Not approved" doesn't mean broken: an algorithm can be secure today and still be due for replacement.

| Status | What it means |
|---|---|
| **Approved long-term** | In the CNSA 2.0 list. Nothing to change for this algorithm. |
| **Approved for now** | Only in the CNSA 1.0 list. Acceptable today; the advisory calls it "an interim solution" (Action 6). Plan a move to the CNSA 2.0 equivalent. |
| **Named for replacement** | In the advisory's own examples (DSA, elliptic curves other than P-384 or P-521 for ECDH or ECDSA, EdDSA, deprecated Diffie-Hellman groups, pairing-based cryptography). The advisory lists these as algorithms "that need to be replaced or hardened" (Action 1). |
| **Not on the approved lists** | In neither list and not named. The advisory asks you to check for "algorithms not approved in CNSA 2.0 or CNSA 1.0" (Action 1). Look for an approved variant (e.g. SHA-384 instead of SHA-256). |
| **Unknown** | See "When a value is unknown". |

Check parameters as well as names: AES needs 256-bit keys, RSA and Diffie-Hellman at least 3072 bits, ECDH
and ECDSA curve P-384, ML-KEM-1024, ML-DSA-87.

## Where each value came from

Give each value a **Source**, in these words:

| Source | Meaning |
|---|---|
| Set in config | Written in the infrastructure or hosting config |
| Set in code | Written in the application code |
| Set by a library (name version) | A default inside a dependency, read from its source |
| Read from state (date) | From a Terraform/OpenTofu state file: what was last deployed |
| Read from Azure/AWS/… (date) | From the provider's live settings, with the user's agreement |
| Tested live (date) | From connecting to the endpoint, e.g. `testssl.sh` |
| Project docs (path, date) | From the project's own documentation |
| Vendor default | From the vendor's docs; link and quote in `lookups.jsonl` |
| Provided by you | Answered by the user |

When sources disagree, show both and say which is more recent. Never overwrite one with another.

## When a value is unknown

Say which kind of unknown it is, because each needs a different next step:

| Write | Meaning | Next step |
|---|---|---|
| Not checked | We didn't look (needs access or a tool) | Offer the check |
| Not documented | The vendor doesn't publish it | Test live, or ask the provider |
| Not supported | The service can't do it | Consider an upgrade, a different plan or provider |
| Turned off | Available but disabled | Show how to turn it on |
| Doesn't apply | Not relevant to this system | Nothing |
