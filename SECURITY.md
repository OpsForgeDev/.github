# Security policy

This policy covers [OpsForge](https://github.com/OpsForgeDev/opsforge).

## Supported version

<!-- release:supported -->
| Version | Supported |
|---|---|
| 0.0.5 (public beta) | Yes |
<!-- /release:supported -->

## Report a vulnerability

Report it privately: open the
[Security tab of the opsforge repository](https://github.com/OpsForgeDev/opsforge/security) and choose
**Report a vulnerability**, or go straight to the
[report form](https://github.com/OpsForgeDev/opsforge/security/advisories/new).

**Never report a vulnerability in a public issue, pull request or discussion.**
Do not include real credentials or secrets in a report.

<!-- release:limits -->
## Known limits in 0.0.5

These are known. The [threat model](https://github.com/OpsForgeDev/opsforge/blob/v0.0.5/docs/security/threat-model.md) says what is and
is not protected. The [known limits](https://github.com/OpsForgeDev/opsforge/blob/v0.0.5/docs/security/known-limits.md) has the full list
and [what is not yet tested](https://github.com/OpsForgeDev/opsforge/blob/v0.0.5/docs/security/known-limits.md#not-yet-tested).

**Kubernetes and Helm**

- **The cluster can change between the diff and the apply.** Nothing compares it again.
- **`helm.upgrade` drops values that are not in the chart or the values file**, such as
  those set before with `--set`.
- **A chart that uses random values, the time or `lookup` can install something else than
  the manifest you saw.** The review names what it finds.
- **A rendered Helm manifest shows secrets** on your terminal, and is stored in your
  state folder. A diff hides what a `Secret` holds, not a value in another object.
- The protected install refuses a kubeconfig that runs a program for the credential, as
  those of EKS, GKE and AKS do.
- `applied` does not mean that pods run.

**Docker**

- **A protected install has no registry logins.** A private base image, or a push that
  needs a login, fails.
- **It often uses Docker's deprecated legacy builder:** when there is no `buildx` in a
  system folder, or when others can change such a folder, as with a group-writable
  `/usr/local/lib`. Compose is refused then.
- **Any program running as you can use the Docker daemon without OpsForge.**

**In general**

- **"Not production" is what you said.** For Terraform it is checked against text only.
- **A program running as you can swap a saved plan before `apply`.**
- Protected mode runs only tools that root owns. `kubectl`, `helm` and `docker` from
  Homebrew need a root-owned copy; `opsforge doctor` says how. Copy them again after an
  upgrade.
- **The binaries are not notarized.**
- **A Homebrew install is unprotected mode.** Docker then uses your own plugins and
  settings.
- No Terraform provider, cloud account, managed cluster or registry with a login has been
  tested, and the new agent instructions have not been run with a real assistant.
<!-- /release:limits -->
