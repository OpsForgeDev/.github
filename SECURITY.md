# Security policy

This policy covers [OpsForge](https://github.com/OpsForgeDev/opsforge).

## Supported version

<!-- release:supported -->
| Version | Supported |
|---|---|
| 0.0.3 (public beta) | Yes |
<!-- /release:supported -->

## Report a vulnerability

Report it privately: open the
[Security tab of the opsforge repository](https://github.com/OpsForgeDev/opsforge/security) and choose
**Report a vulnerability**, or go straight to the
[report form](https://github.com/OpsForgeDev/opsforge/security/advisories/new).

**Never report a vulnerability in a public issue, pull request or discussion.**
Do not include real credentials or secrets in a report.

<!-- release:limits -->
## Known limits in 0.0.3

These are known. The [threat model](https://github.com/OpsForgeDev/opsforge/blob/v0.0.3/docs/security/threat-model.md) says what is and
is not protected. The [known limits](https://github.com/OpsForgeDev/opsforge/blob/v0.0.3/docs/security/known-limits.md) has the full list
and [what is not yet tested](https://github.com/OpsForgeDev/opsforge/blob/v0.0.3/docs/security/known-limits.md#not-yet-tested).

- **"Not production" is checked against text, not against where Terraform connects.**
  Use credentials that cannot reach production.
- **A program running as you can swap a saved plan before `apply`.** What it puts
  there runs under your approval.
- **Docker works only in unprotected mode, and is untested there.**
- **The binaries are not notarized.** macOS is expected to block an archive
  downloaded with a browser.
- **A Homebrew install is unprotected mode.**
- No Terraform provider and no cloud account has been tested.
- A request waits 15 minutes in all, the time you read included.
- `SHA256SUMS` is unsigned and comes from the same place as the archives.
<!-- /release:limits -->
