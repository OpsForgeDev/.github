# OpsForge

OpsForge is a local-first engine. It holds no AI: you use your own assistant (Claude
Code or Copilot CLI).

<!-- release:status -->
An AI assistant proposes Terraform and file changes; nothing runs
until you approve it in your own terminal.

## 0.0.3 is a public beta

macOS on Apple silicon, or Linux on arm64 or amd64.

Limits to know first:

- "Not production" is checked against text, not against where Terraform connects.
- A program running as you can swap a saved plan before `apply`.
- Docker works only in unprotected mode, and is untested there.
- The binaries are not notarized.
- A Homebrew install is unprotected mode.
- No Terraform provider and no cloud account has been tested.
- A request waits 15 minutes in all, the time you read included.
- `SHA256SUMS` is unsigned and comes from the same place as the archives.

## Links

- [Release 0.0.3 and its notes](https://github.com/OpsForgeDev/opsforge/releases/tag/v0.0.3)
- [Install](https://github.com/OpsForgeDev/opsforge/blob/v0.0.3/docs/getting-started/install.md)
<!-- /release:status -->
- [Website](https://opsforgedev.com)
- [Documentation](https://opsforgedev.com/docs/)
- [Security policy and known limits](https://github.com/OpsForgeDev/opsforge/security/policy)
