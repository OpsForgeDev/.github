# OpsForge

OpsForge is a local-first engine. It holds no AI: you use your own assistant (Claude
Code or Copilot CLI).

<!-- release:status -->
An AI assistant proposes Terraform, Kubernetes, Helm, Docker and file
changes; nothing runs until you approve it in your own terminal.

## 0.0.5 is a public beta

macOS on Apple silicon, or Linux on arm64 or amd64.

Limits to know first:

**Kubernetes and Helm**

- The cluster can change between the diff and the apply.
- `helm.upgrade` drops values that are not in the chart or the values file, such as those set before with `--set`.
- A chart that uses random values, the time or `lookup` can install something else than the manifest you saw.
- A rendered Helm manifest shows secrets on your terminal, and is stored in your state folder.
- The protected install refuses a kubeconfig that runs a program for the credential, as those of EKS, GKE and AKS do.
- `applied` does not mean that pods run.

**Docker**

- A protected install has no registry logins.
- It often uses Docker's deprecated legacy builder: when there is no `buildx` in a system folder, or when others can change such a folder, as with a group-writable `/usr/local/lib`.
- Any program running as you can use the Docker daemon without OpsForge.

**In general**

- "Not production" is what you said.
- A program running as you can swap a saved plan before `apply`.
- Protected mode runs only tools that root owns.
- The binaries are not notarized.
- A Homebrew install is unprotected mode.
- No Terraform provider, cloud account, managed cluster or registry with a login has been tested, and the new agent instructions have not been run with a real assistant.

## Links

- [Release 0.0.5 and its notes](https://github.com/OpsForgeDev/opsforge/releases/tag/v0.0.5)
- [Install](https://github.com/OpsForgeDev/opsforge/blob/v0.0.5/docs/getting-started/install.md)
<!-- /release:status -->
- [Website](https://opsforgedev.com)
- [Documentation](https://opsforgedev.com/docs/)
- [Security policy and known limits](https://github.com/OpsForgeDev/opsforge/security/policy)
