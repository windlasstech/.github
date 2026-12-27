# Security Policy

Thank you for helping keep this project and its users safe. We take security seriously. This
document covers how to report vulnerabilities, what is in scope, and how the project's supply chain
integrity works.

## Audience and Access Model

This public policy routes each audience to the requirements that apply to it:

- **External contributors** are people contributing without explicitly provisioned Windlass internal
  access. Follow the [external contributor path](./CONTRIBUTING.md#external-contributor-path).
  Public contribution must not require Windlass-issued credentials, Dev Machine Guard, fnox,
  Bitwarden Secrets Manager (BWS), or organization secrets. Credential-free contribution does not
  guarantee a credential-free build in every repository; the external path explains
  repository-specific limitations.
- **Vulnerability reporters** should use the private channels in
  [Reporting a Vulnerability](#reporting-a-vulnerability). No Windlass credential is required to
  report a vulnerability.
- **Artifact consumers and verifiers** can follow [Verifying Artifacts](#verifying-artifacts).
  Public artifact verification does not confer Windlass access. Private artifacts retain their
  access and verification requirements.
- **Authorized Windlass members** are explicitly provisioned for specific internal work. Access to
  local secrets additionally requires approved local-secret access and devices.
- **Repository maintainers** are authorized members responsible for repository settings and
  repository/client integration within their assigned repositories.
- **Windlass security owners** are authorized members responsible for organization security policy
  and central controls, including Secure Registry policy.
- **Trusted Windlass-managed CI jobs** are approved automation identities that receive only
  task-scoped credentials through protected facilities.

Organization membership alone does not grant every credential, repository, artifact, or internal
resource. Windlass access is provisioned per role and task.

For role-specific boundaries, see the audience and access models for
[SLSA compliance](./docs/security/slsa-compliance-framework.md#audience-and-access-model),
[workflow hardening](./docs/security/workflow-hardening.md#audience-and-access-model),
[artifact attestations](./docs/security/artifact-attestations.md#audience-and-access-model),
[dependency security](./docs/security/dependency-security.md#audience-and-access-model), and
[secrets management](./docs/security/secrets-management.md#audience-and-access-model).

## Scope

This policy applies to repositories under this organization.

- Public repositories: client, protocol, and conformance assets
- Private repositories: backend, infrastructure, and internal operations

Do not disclose sensitive details publicly until we complete coordinated remediation.

## Out of Scope

The following are normally out of scope:

- Cosmetic/content issues without security impact
- Vulnerabilities in upstream repositories that we do not distribute yet (report these to the
  upstream project directly)
- DoS volume testing without prior approval
- Reports based only on missing best-practice headers without exploitability

## Reporting a Vulnerability

Please report vulnerabilities privately:

- Preferred: GitHub Security Advisories. Use the `Security > Advisories` tab to submit a private
  report.
- Alternate: Send a report to [oss-security@windlasstech.com](mailto:oss-security@windlasstech.com).

### What to Include

1. Affected repository and commit/tag/version
2. Description of the vulnerability and its potential impact
3. Reproduction steps or proof of concept
4. Suggested mitigation (if available)

### Response Timeline

| Step                              | Timeline                                      |
| --------------------------------- | --------------------------------------------- |
| Acknowledgment of report          | 3 business days                               |
| Triage and severity assessment    | 7 business days                               |
| Fix for critical or high severity | 14 days                                       |
| Fix for medium or low severity    | 30 days                                       |
| Public disclosure                 | After fix is released, or 90 days from report |

These timelines are best-effort commitments and are not guaranteed SLAs. Complex issues may take
longer, but we will keep you informed of progress, at least every 7 business days until closure.

## Disclosure Policy

We follow coordinated disclosure:

1. The reporter submits a private vulnerability report.
2. We acknowledge, triage, and work on a fix privately.
3. Once a fix is released, we publish a GitHub Security Advisory with full details.
4. The reporter is credited in the advisory unless they request anonymity.
5. If no fix is released within 90 days, the reporter may disclose publicly.

We will not take legal action against researchers who report vulnerabilities in good faith and
follow this policy.

## Safe Harbor

We support good-faith security research.

Please do not:

- Access non-public data beyond what is required to prove impact
- Degrade service availability
- Social engineer, spam, or perform destructive testing

## Security Monitoring

### Audit Logging

- All workflow runs are logged via GitHub's audit log
- BWS logs retrieval, not subsequent use of a credential or reads of local credential files
- Deployment activity is tracked
- StepSecurity Secure Registry Policy Evaluations record package requests that pass through the
  service, including policy outcomes and source attribution when configured

### Vulnerability Scanning

- Dependabot alerts are enabled on all repositories
- Code scanning with CodeQL runs on all PRs
- OSV Scanner runs on PRs and scheduled full scans
- Secret scanning prevents credential leakage

### OpenSSF Scorecard

This organization uses [OpenSSF Scorecard](https://securityscorecards.dev/) to continuously monitor
security posture:

- Binary artifacts
- Branch protection
- Code review
- Dependency update tool
- Fuzzing
- License
- Maintained
- Pinned dependencies
- SAST
- Security policy
- Signed releases
- Token permissions
- Vulnerabilities

## Supply Chain Integrity

This organization follows the [SLSA (Supply-chain Levels for Software Artifacts)](https://slsa.dev/)
framework to ensure software supply chain security. Detailed implementation guidance is available in
the companion documents linked below.

### At a Glance

- Build L1/L2 required; Build L3+ target wherever feasible
- Source L1/L2 required; Source L3 controls followed wherever feasible
- Source L4 not achievable in a 1-person organization
- SHA-pinned workflows, hardened runners, least-privilege permissions
- StepSecurity Enterprise: Harden Runner required on all repositories (public and private), minimum
  audit mode, with block-mode egress filtering recommended after baselining outbound destinations
- StepSecurity Secure Registry policies for supported dependency ecosystems, with repository-level
  package-manager integration and Policy Evaluations verification
- Authorized members use
  [Dev Machine Guard Package Config Policies](./docs/security/dev-machine-guard.md#package-config-policies)
  for managed Secure Registry clients on approved devices, including approved literal per-user
  credentials. Manual clients use BWS and
  [fnox shell integration](./docs/security/secrets-management.md#activate-the-low-risk-secure-registry-key)
  with native interpolation or committed project `fnox.toml` derivations. Trusted CI continues to
  use BWS.
- [Secret risk tiers](./docs/security/secrets-management.md#risk-tiers) govern local delivery.
  GitHub Actions-only secrets default to native GitHub encrypted secrets.
- Lockfiles committed, dependency review, OSV scanning
- Signed commits, protected branches, OIDC, release integrity
- Build provenance and SBOM attestations for released artifacts
- Linked artifacts metadata for registry-published release artifacts

### Detailed Requirements

| Topic                                  | Companion document                                                                         |
| :------------------------------------- | :----------------------------------------------------------------------------------------- |
| SLSA compliance framework              | [docs/security/slsa-compliance-framework.md](./docs/security/slsa-compliance-framework.md) |
| Workflow hardening                     | [docs/security/workflow-hardening.md](./docs/security/workflow-hardening.md)               |
| Artifact attestations                  | [docs/security/artifact-attestations.md](./docs/security/artifact-attestations.md)         |
| Dependency security                    | [docs/security/dependency-security.md](./docs/security/dependency-security.md)             |
| Dev Machine Guard and package managers | [docs/security/dev-machine-guard.md](./docs/security/dev-machine-guard.md)                 |
| Secrets management                     | [docs/security/secrets-management.md](./docs/security/secrets-management.md)               |

### Dependency Acquisition Integrity

Windlass security owners must manage StepSecurity Secure Registry policies centrally for supported
package ecosystems. These policies apply only to package requests routed through Secure Registry.
Saving the dashboard configuration does not by itself change package-manager behavior on authorized
members' approved local machines or in CI.

Repository maintainers must configure the applicable package manager or artifact repository manager
for repository and client integration, protect registry credentials, permit required network
destinations, and verify package resolution and download requests in Policy Evaluations. Secure
Registry complements lockfiles, Dependabot cooldowns, install-time release-age gates, Dependency
Review, and OSV Scanner; it does not replace them.

Do not force Secure Registry through committed package-manager settings. External contributors
retain their normal public sources. On approved devices, follow
[client configuration](./docs/security/dev-machine-guard.md#client-configuration) for per-user setup
and the
[fnox activation procedure](./docs/security/secrets-management.md#activate-the-low-risk-secure-registry-key)
for manual credential delivery. The key is classified as **Low** in the
[Windlass secret risk-tier model for local credential delivery](./docs/security/secrets-management.md#risk-tiers);
see the
[Secure Registry key risk assessment](./docs/security/secrets-management.md#secure-registry-assessment)
for the accepted managed-literal and manual-injection risks. Trusted CI retrieves
`STEPSECURITY_REGISTRY_KEY` from BWS.

Keep lockfiles committed and skip lifecycle scripts where supported. Run necessary reviewed scripts
separately without access to registry credentials, including local credential files and activated
environments that do not explicitly require registry access.

Detailed policy ownership, repository onboarding, ecosystem-specific routing requirements, and
verification procedures are documented in
[Dependency Security: Secure Registry](./docs/security/dependency-security.md#secure-registry).
GitHub Actions integration and egress requirements are documented in
[Workflow Hardening: Secure Registry in GitHub Actions](./docs/security/workflow-hardening.md#secure-registry-in-github-actions).

### Source and Workflow Integrity

Source and workflow controls are implemented through signed commits, protected branches, SHA-pinned
actions, hardened runners, least-privilege workflow permissions, and OIDC-based cloud
authentication.

All repositories, public and private, run
[`step-security/harden-runner`](https://github.com/step-security/harden-runner) in at least audit
mode under the organization's StepSecurity Enterprise plan. Once a workflow's baseline of outbound
destinations is established, the recommended configuration is `egress-policy: block` with an
`allowed-endpoints` allow-list so all other egress traffic is blocked. Where a
[StepSecurity Maintained Action](https://docs.stepsecurity.io/github-actions/actions/stepsecurity-maintained-actions)
exists for a third-party action in use, the maintained replacement is preferred.

- Source track requirements, branch protection controls, and commit signing expectations are
  documented in
  [SLSA Compliance Framework: SLSA Source Track Requirements](./docs/security/slsa-compliance-framework.md#slsa-source-track-requirements).
- GitHub Actions hardening, permission patterns, and OIDC provider examples are documented in
  [Workflow Hardening](./docs/security/workflow-hardening.md).

### Secrets Management

Apply the [secret risk tiers](./docs/security/secrets-management.md#risk-tiers) before choosing
local delivery. Treat unclassified secrets as High. For BWS and fnox procedures, see
[Secrets Management](./docs/security/secrets-management.md). Dev Machine Guard-managed Secure
Registry clients need neither tool. Manual clients use the documented
[BWS and fnox activation path](./docs/security/secrets-management.md#activate-the-low-risk-secure-registry-key)
with the machine-wide `STEPSEC_DEVICE_ID` shared by Dev Machine Guard and native client
configuration. Never commit credentials.

Secrets needed only in GitHub Actions must use native GitHub encrypted secrets at the narrowest
appropriate Organization, repository, or environment scope by default. Secrets needed on both
authorized members' approved local machines and CI may be managed and retrieved through BWS. Other
CI systems and service clients must use their approved protected secret facilities.

Use a dedicated CI machine account for each BWS project or approved use, with its bootstrap token in
a project- or use-specific GitHub encrypted secret, never a member's local bootstrap token. For
Secure Registry, the shared GitHub Organization secret is `BWS_SECURE_REGISTRY_ACCESS_TOKEN`,
limited to the designated machine account with read-only access only to project
`20977823-c2c1-4665-91c2-b52a011ab6be`. See
[Secrets Management: CI and Service Boundaries](./docs/security/secrets-management.md#ci-and-service-boundaries).

### Release Integrity

- **GPG-signed tags**: All release tags are GPG-signed annotated tags
- **Cryptographically signed commits**: All commits on `main` must be signed with GPG, SSH, or
  Sigstore gitsign (enforced by repository rulesets)
- **Linear history**: Squash-merge-only policy prevents history rewriting; force-push to `main` is
  blocked
- **CI gate**: All required status checks must pass before any merge to `main`
- **SLSA Build L3+ provenance**: Released artifacts should use SLSA GitHub Generator builders or
  reusable workflow based attestation to produce hardened Build L3+ provenance wherever feasible
- **Baseline build provenance attestations**: If an L3+ path is not available for a repository yet,
  released artifacts intended to be run, installed, deployed, or downloaded must still include
  signed provenance attestations
- **SBOM attestations and release assets**: Released binaries and container images must include
  signed SPDX and CycloneDX SBOM attestations when the build can generate them, and public releases
  should publish the same SBOM files as release assets
- **Linked artifacts metadata**: Registry-published release artifacts should upload storage metadata
  to GitHub's linked artifacts page through `actions/attest` or the artifact metadata API

Implementation requirements for provenance, SBOM attestations, linked artifacts uploads, and release
verification are documented in [Artifact Attestations](./docs/security/artifact-attestations.md).

## Verifying Artifacts

Artifact consumers and verifiers can verify the authenticity, integrity, and provenance of artifacts
from this organization using GitHub artifact attestations and SLSA provenance verification tools.

Verification confirms:

1. **Authenticity**: The artifact was built by the claimed repository
2. **Integrity**: The artifact has not been tampered with since build
3. **Provenance**: The artifact's build process is documented
4. **Source**: The exact source code revision used to build the artifact is known
5. **Build environment**: The workflow that produced the artifact is identified

Detailed verification commands for binaries, container images, SBOM attestations, and SLSA
provenance are documented in
[Artifact Attestations: Verification Expectations](./docs/security/artifact-attestations.md#verification-expectations).

## References

Detailed reference lists for each topic are available in the companion documents:

- [SLSA Framework references](./docs/security/slsa-compliance-framework.md#references)
- [GitHub Actions and Step Security references](./docs/security/workflow-hardening.md#references)
- [Artifact attestation references](./docs/security/artifact-attestations.md#references)
- [Dependency security references](./docs/security/dependency-security.md#references)
- [Dev Machine Guard and Package Manager Configuration](./docs/security/dev-machine-guard.md)
- [Secrets management references](./docs/security/secrets-management.md#references)
