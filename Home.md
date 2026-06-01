# win11_release_guard Wiki

Welcome to the technical wiki for `win11_release_guard`.

This wiki keeps the long-form documentation out of the repository landing page while preserving the implementation details for administrators, integrators, and future maintainers.

## Start Here

| Page | Use it for |
| --- | --- |
| [Quick Start](Quick-Start) | Install, run, and verify the tool quickly. |
| [Reference Manual](Reference-Manual) | Full pre-wiki README content preserved as a detailed reference. |
| [Policy Feed and Signing](Policy-Feed-and-Signing) | Ed25519 trust model, key rotation, policy feed behavior. |
| [Automation and Security](Automation-and-Security) | CodeQL, Dependabot, action pinning, workflow security. |
| [Architecture Insight](Architecture-Insight) | Design rationale and source hierarchy. |
| [Operations Checklist](Operations-Checklist) | Final verification commands and release hygiene. |

## Public Endpoints

- Landing page: https://avnsx.github.io/win11_release_guard/
- Policy JSON: https://avnsx.github.io/win11_release_guard/windows-release-policy.json
- Signature: https://avnsx.github.io/win11_release_guard/windows-release-policy.json.sig
- Manifest: https://avnsx.github.io/win11_release_guard/policy-manifest.json

## Runtime Model

`win11_release_guard` uses a signed public policy feed. Runtime clients do not authenticate to GitHub and do not need private repository access. Local Windows signals describe the installed state; the signed policy decides the broad-fleet target.
