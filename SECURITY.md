# Security policy

This policy covers [OpsForge](https://github.com/OpsForgeDev/opsforge).

## Supported version

| Version | Supported |
|---|---|
| 0.0.1 (public beta) | Yes |

## Report a vulnerability

Report it privately: open the
[Security tab of the opsforge repository](https://github.com/OpsForgeDev/opsforge/security) and choose
**Report a vulnerability**, or go straight to the
[report form](https://github.com/OpsForgeDev/opsforge/security/advisories/new).

**Never report a vulnerability in a public issue, pull request or discussion.**
Do not include real credentials or secrets in a report.

## Known limits in 0.0.1

These are known. The
[threat model](https://github.com/OpsForgeDev/opsforge/blob/v0.0.1/docs/threat-model.md) says what is and is not
protected, and lists more.

- **"Not production" is not enforced on where Terraform connects.** It is what
  you said about the environment's variables. A `provider` or `backend` block can
  choose another account or region. The warning about this is a hint: it misses
  many cases and looks the same when a value changes.
- **A program running as you can swap a saved plan before `apply`.** What it puts
  there runs under your approval.
- **Docker works only in unprotected mode, and is untested there.** An
  unprotected install has never been run end to end with Docker.
- **The binaries are not notarized.**
- **A Homebrew install is unprotected mode.** Adding the agent and approving with
  Touch ID from a Homebrew install are untested.
- No Terraform provider and no cloud account has been tested.
- A review that takes longer than five minutes to read is refused at approval.
- On an Apple silicon Mac, installing from the release gave a protected install;
  Touch ID approval from that install has not been run.
- On Linux, installing from the release has not been run.
- `SHA256SUMS` is unsigned and comes from the same place as the archives.
