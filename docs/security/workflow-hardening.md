# Workflow Hardening

> [!NOTE]  
> This page is part of the Windlass organization security policy. Start with
> [SECURITY.md](../../SECURITY.md).

## Audience and Access Model

This page applies the
[organization-wide audience and access model](../../SECURITY.md#audience-and-access-model) to
workflow hardening:

- **External contributors** may propose workflow changes through the
  [external contributor path](../../CONTRIBUTING.md#external-contributor-path). They receive no
  Windlass protected secrets or Windlass repository or organization administrative access. Their
  pull-request code remains subject to the untrusted-PR restrictions in this policy.
- **Authorized Windlass members** may author and test workflows within explicitly granted repository
  access. Organization membership alone grants no protected secrets, administrative access, or
  central policy ownership.
- **Repository maintainers** review workflow pull requests, implement the required controls, and
  administer repository protected settings within their delegated permissions.
- **Windlass security owners** govern organization-wide runner policy, Secure Registry policy,
  permission standards, and security exceptions.
- **Trusted Windlass-managed CI jobs** receive only the job-scoped permissions and credentials
  required for their approved tasks. Untrusted pull-request jobs receive no protected registry,
  bootstrap, or deployment credentials.
- **External reusable-workflow callers** are distinct from external contributors to Windlass. Called
  workflows execute on the caller's runners in the caller's own context, with the caller's
  permissions and secrets. Calling a public Windlass workflow grants no Windlass protected access,
  and the [external-caller SHA-pinning rule](#internal-reusable-workflows) continues to apply.

All GitHub Actions workflows enforce supply-chain protections:

## Action References

- **SHA-pinned actions**: Every `uses:` reference is pinned to the full 40-character commit SHA (not
  a mutable tag like `@v4`). This prevents supply-chain attacks where a tag is silently repointed to
  a compromised commit. Dependabot keeps SHAs up to date automatically via weekly PRs.

  Example:

  ```yaml
  # Correct - SHA pinned with version comment
  - uses: actions/checkout@de0fac2e4500dabe0009e67214ff5f5447ce83dd # v6.0.2

  # Incorrect - mutable tag
  - uses: actions/checkout@v6
  ```

### Internal Reusable Workflows

Reusable workflows published from `windlasstech/.github` are exempt from the SHA-pinning
requirement, for two distinct reasons:

- **Local references** (`uses: $/.github/workflows/...`): GitHub resolves local reusable workflow
  paths at the caller workflow's own commit, so there is no separate ref to pin. The `$/` prefix
  identifies a same-repository workflow at that commit; resolution does not depend on the
  checked-out workspace. The reference is structurally immutable, and every change is reviewed in
  the same commit as its callers.
- **Cross-repository references** (`uses: windlasstech/.github/...@main`): Windlass consumer
  repositories reference these workflows by branch name as a deliberate risk acceptance, not as a
  security equivalent of SHA pinning. The `.github` repository is managed within the same
  organizational trust boundary, and `@main` propagates centrally reviewed changes to all consumers
  immediately, without per-consumer version management. The accepted trade-off is that any change to
  the default branch (including a transient malicious or erroneous change) can execute in consumer
  workflow contexts, with the caller's granted permissions and secrets, before consumer-specific
  adoption. This risk is mitigated, not eliminated, by protected branches, signed commits, required
  CI, least-privilege permissions, and Harden Runner coverage. Windlass consumers running
  high-privilege workflows (release or deployment jobs holding `id-token: write` or similarly
  sensitive grants) may instead pin to a full-length commit SHA for per-repository rollout control.
  Callers outside the Windlass organization are outside this trust boundary and must pin a
  full-length commit SHA rather than `@main`.

This exception applies only to Windlass-owned reusable workflows in this repository. It does not
extend to any third-party action or workflow.

## Third-Party Action Selection

- **StepSecurity Maintained Actions preferred**: When a third-party action is needed, check whether
  a
  [StepSecurity Maintained Action](https://docs.stepsecurity.io/github-actions/actions/stepsecurity-maintained-actions)
  replacement exists and prefer it. Maintained Actions are hardened, continuously monitored forks of
  popular community actions. The
  [StepSecurity Action Advisor](https://app.stepsecurity.io/action-advisor?tab=maintained)
  identifies which actions in a workflow have maintained replacements, and StepSecurity can open
  [automated pull requests that swap third-party actions for their maintained equivalents](https://www.stepsecurity.io/blog/replace-third-party-actions-with-stepsecurity-maintained-actions-via-automated-pull-requests).
- SHA-pinning is mandatory for all actions, including StepSecurity Maintained Actions.

## Workflow Linting

Lint all workflow files with
[`windlasstech/actionlint-hardened-action`](https://github.com/windlasstech/actionlint-hardened-action).
This action runs [actionlint](https://github.com/rhysd/actionlint) from a SHA-pinned Docker image
and checks workflow correctness, including common workflow mistakes, invalid expressions, and
missing permissions. actionlint remains the blocking workflow-correctness check; zizmor provides
complementary security analysis and does not replace it.

Add the action to CI after checkout:

```yaml
- name: Lint workflow files with actionlint
  uses: windlasstech/actionlint-hardened-action@043a16f2538fe7bee89d8e19bbd5292e925210e0 # v1.0.0
  with:
    paths: |
      .github/workflows/*.yml
      .github/workflows/*.yaml
```

For repository-wide workflow validation, include this step in the repository lint workflow so every
workflow change is checked automatically.

The four actionlint ignore regexes in `.github/workflows/lint.yml` are temporary and apply only to
the four exact local reusable workflow paths that use `$/`; they do not suppress other workflow
diagnostics. Remove them after upstream actionlint PR #732 is merged and released with official `$/`
support.

### Workflow Security Audits

Use [`zizmorcore/zizmor-action`](https://github.com/zizmorcore/zizmor-action) for complementary
security-focused workflow analysis. In v0.9.2, the default persona is `regular`; inherited input
defaults are `advanced-security: true`, `online-audits: true`, and `version: latest`.

The current local configuration sets `strict-collection: true`, so collected workflow parse and
schema errors are fatal. It inherits the upstream v0.9.2 `fail-on-no-inputs: true` default, so an
empty input collection fails the run. Retain this default unless empty audit coverage is explicitly
accepted.

Keep `zizmorcore/zizmor-action` pinned to a full 40-character commit SHA. Windlass intentionally
retains `version: latest` so new zizmor audits and fixes apply without a separate updater. The
executable can change between runs independently of the pinned action, so identical workflow commits
can produce different findings; this non-reproducibility is an accepted trade-off. Action-reference
SHA pinning and zizmor tool-version selection are separate controls.

With `advanced-security: true`, the action uploads SARIF results to GitHub code scanning. Findings
alone do not fail the job; this does not suppress operational failures. Use GitHub code-scanning
rulesets when findings must block merges.

Keep workflow-level permissions empty or read-only. Public repositories using the default Advanced
Security upload mode require job-scoped `security-events: write`.

Private repositories without the required GitHub Advanced Security or Code Quality entitlement must
set `advanced-security: false` and omit `security-events: write`. This includes all current Windlass
private repositories because neither paid service is enabled. In this mode, zizmor reports findings
to the console and uses normal finding-related exit codes instead of uploading SARIF. Private
checkouts still require `contents: read`; do not remove permissions required for repository access.
If the required entitlement is added later, Advanced Security mode additionally requires
`contents: read` and `actions: read`.

Every analysis job must start with Harden Runner under [Runner Security](#runner-security).
`egress-policy: audit` is the floor; progress to `block` after baselining. No read-only or
analysis-only exemption applies.

## Runner Security

- **Harden Runner (required, all repositories)**: Windlass uses StepSecurity Enterprise, so every
  job in every repository, public **and** private, must start with
  [`step-security/harden-runner`](https://github.com/step-security/harden-runner). The minimum
  permitted configuration is audit mode (`egress-policy: audit`), which logs all outbound network
  calls and provides visibility into unexpected egress from CI runners. Enterprise coverage removes
  the previous limitation where Harden Runner insights were unavailable on private repositories.

- **Recommended progression to block mode**: Once audit mode has established a baseline of a
  workflow's outbound destinations, switch to `egress-policy: block` with an `allowed-endpoints`
  allow-list so all egress traffic except the approved endpoints is blocked. Audit mode is the
  floor, not the target state:

  ```yaml
  - name: Harden the runner (Block all outbound calls except allowed endpoints)
    uses: step-security/harden-runner@dc2769abcc0fcfbadfc1df54081c1608579ef6b2 # v2.22.2
    with:
      egress-policy: block
      allowed-endpoints: >
        api.github.com:443  
        github.com:443
  ```

### Harden Runner in Reusable Workflows

Harden Runner must live inside the reusable workflow itself, as the first step of each of its jobs.
Two structural reasons rule out caller-side placement:

- A caller job that invokes a reusable workflow via `jobs.<id>.uses:` cannot define `steps:`, so the
  caller cannot wrap the call with its own Harden Runner step.
- Every job executes on a fresh ephemeral runner VM allocated in the caller's context, and Harden
  Runner monitors only the runner of the job it executes in. A step in any other caller job observes
  nothing about the called workflow's job.

This repository's reusable workflows (OSV Scanner PR Diff Scan/Repository Scan, Dependency Review,
Scorecard) therefore ship Harden Runner built in, with `egress-policy: audit` as the non-removable
floor.

- **Caller-configurable policy**: The reusable workflows expose an `egress-policy` input (string,
  default `audit`) and an `allowed-endpoints` input (string, default empty, one endpoint per line
  such as `api.github.com:443`, effective only with `egress-policy: block`) so callers can opt into
  block mode. No input can disable Harden Runner or drop below audit.

> [!WARNING]  
> Block mode fails the job when a required endpoint is missing from the allow-list. Follow the
> progression recommended above: establish a baseline in audit mode first, then switch to
> `egress-policy: block` with a complete `allowed-endpoints` list.

- **Policy Store**: On StepSecurity Enterprise, when a reusable workflow is called, the calling
  repository's policy applies, not the policy of the repository hosting the reusable workflow.
  Organization-wide block policies can therefore be managed centrally in the Policy Store without
  per-workflow input wiring.

- **Callers outside the organization**: These reusable workflows are public and may be called from
  other organizations. Harden Runner executes on the caller's runner in the caller's context, so
  external callers get audit-mode coverage without any Windlass-side configuration. Note that the
  Community tier covers public repositories only.

- **Ephemeral environments**: All builds use fresh, isolated runners with no persistence between
  builds

## Secure Registry in GitHub Actions

Jobs that resolve dependencies from supported ecosystems must use the StepSecurity Secure Registry
integration described in
[Dependency Security: Secure Registry](./dependency-security.md#secure-registry). Windlass security
owners own dashboard policy configuration, while repository maintainers configure CI package-manager
routing.

### Optional tokenless integration for npm-registry downloads

For package installations from the npm registry on GitHub-hosted runners, Harden Runner v2.24.0 or
later can route requests through Secure Registry through its `secure-registry` input or Harden
Runner policy. This integration depends on the registry ecosystem and whether the client reads the
npm configuration written by Harden Runner, not on whether the invoked command is `npm`. npm, pnpm,
and supported Bun versions can therefore use this mechanism when their client, version, lockfile,
and registry configuration are covered. It does not imply full download routing for every
npm-compatible client or setup. Consult the
[Community Tier Package manager coverage](https://docs.stepsecurity.io/packages/secure-registry/community-tier/coverage-and-limitations#package-manager-coverage)
table for client-specific behavior and limitations. That table documents Community Tier behavior;
verify Enterprise coverage for the intended client and lockfile before relying on it.

This path does not require separate manual npm registry configuration or an npm registry token
secret. Pin a reviewed full-length commit SHA for a compatible Harden Runner version; do not reuse
an older example pin that predates v2.24.0. SHA-pinning is mandatory.

### Manual integrations with the shared BWS secret

Use the ecosystem-specific manual integration for package managers and environments where the
optional Harden Runner integration for npm-registry downloads is not applicable. Use one common API
key for every Secure Registry-supported ecosystem. Use the same CI/CD authentication and
source-attribution pattern for all supported ecosystems; official npm CI examples illustrate the
pattern rather than an npm-only limitation. Package-manager registry configuration is
ecosystem-specific.

Store the shared Secure Registry API key in Bitwarden Secrets Manager (BWS) as
`STEPSECURITY_REGISTRY_KEY`. Trusted GitHub Actions jobs retrieve it using the designated machine
account with read-only access only to project `20977823-c2c1-4665-91c2-b52a011ab6be`. Supply that
account's bootstrap token through the shared GitHub Organization secret
`BWS_SECURE_REGISTRY_ACCESS_TOKEN`, available only to selected repositories and trusted workflows.
Never commit the raw key to workflow YAML, package-manager configuration, or lockfiles. Do not
duplicate it in GitHub secrets or variables.

Apply the CI machine-account, bootstrap-token scope, EU cloud, trusted-job, masking, and
secret-lifetime requirements in
[Secrets Management: CI and Service Boundaries](./secrets-management.md#ci-and-service-boundaries),
and the key access and primary/secondary rotation requirements in
[Dependency Security: Repository Integration Responsibilities](./dependency-security.md#repository-integration-responsibilities).

On authorized developer devices, use
[Dev Machine Guard and Package Manager Configuration](./dev-machine-guard.md#package-config-policies)
for managed npm/Bun/pnpm, pip/uv and Go. Their literal device-suffixed Secure Registry credentials
may persist only in the native per-user files approved in
[Credential File Lifecycle](./dev-machine-guard.md#credential-file-lifecycle). Manual clients use
[BWS and fnox shell integration](./secrets-management.md#activate-the-low-risk-secure-registry-key)
with native interpolation or committed project `fnox.toml` derivations from the canonical unsuffixed
key and machine-wide `STEPSEC_DEVICE_ID`; never persist raw or resolved keys in manual native files.
This local split does not change CI secret boundaries. Never copy managed credential files to
runners.

Artifact repository managers and non-GitHub service clients must use the protected credential
facility described in the Setup Guide. Follow the official Setup Guide when adding GitHub Actions
source attribution.

Include this step before each consuming example in the **same job**. The registry key's BWS secret
UUID is `28981c45-874a-4b35-8e59-b525013ace66`. Retrieve the key only in trusted jobs; never expose
it to untrusted pull-request code.

```yaml
- name: Retrieve the Secure Registry API key from BWS
  id: retrieve-registry-key
  uses: bitwarden/sm-action@1238aae8fc64b212641190a9227c8a734ab1a793 # v3.0.1
  with:
    access_token: ${{ secrets.BWS_SECURE_REGISTRY_ACCESS_TOKEN }}
    cloud_region: eu
    secrets: |
      28981c45-874a-4b35-8e59-b525013ace66 > STEPSECURITY_REGISTRY_KEY
    set_env: false
```

The `cloud_region: eu` setting follows the canonical BWS policy linked above.

`set_env` defaults to `true`. This example sets it to `false` so later steps do not automatically
inherit the key in their environment. The action masks the key and exposes it as the
`STEPSECURITY_REGISTRY_KEY` output of `retrieve-registry-key`. Map that output to `SS_REGISTRY_KEY`
only in trusted steps that need it in the same job. Never print the key.

The following PyPI/uv, Go, and Cargo snippets illustrate the shared pattern. They are examples, not
an exhaustive list of supported ecosystems.

#### PyPI/uv example

```yaml
- name: Install dependencies
  env:
    IDENTIFIER: "gha:${{ github.repository }}/${{ github.run_id }}/${{ job.check_run_id }}"
    SS_REGISTRY_KEY: ${{ steps.retrieve-registry-key.outputs.STEPSECURITY_REGISTRY_KEY }}
  run: |
    IDENTIFIER_ENC=$(jq -rn --arg v "$IDENTIFIER" '$v|@uri')
    export UV_INDEX_URL="https://windlasstech:${SS_REGISTRY_KEY}::${IDENTIFIER_ENC}@registry.stepsecurity.io/python/simple"
    uv pip install -r requirements.txt
```

#### Go example

```yaml
- name: Build
  env:
    IDENTIFIER: "gha:${{ github.repository }}/${{ github.run_id }}/${{ job.check_run_id }}"
    SS_REGISTRY_KEY: ${{ steps.retrieve-registry-key.outputs.STEPSECURITY_REGISTRY_KEY }}
  run: |
    IDENTIFIER_ENC=$(jq -rn --arg v "$IDENTIFIER" '$v|@uri')
    export GOPROXY="https://windlasstech:${SS_REGISTRY_KEY}::${IDENTIFIER_ENC}@registry.stepsecurity.io/go"
    go build ./...
```

Leave `GOSUMDB` at its default and never set `GOSUMDB=off`. Direct verification against
`sum.golang.org` stays intact when **Proxy Checksum Database** is off. Leave that setting off unless
runners cannot reach `sum.golang.org`, as described in
[Dependency Security: Ecosystem-Specific Routing Requirements](./dependency-security.md#ecosystem-specific-routing-requirements).

#### Cargo example

```yaml
- name: Configure the secure registry
  env:
    CARGO_HOME: ${{ runner.temp }}/cargo
    SS_REGISTRY_KEY: ${{ steps.retrieve-registry-key.outputs.STEPSECURITY_REGISTRY_KEY }}
  run: |
    mkdir -p "$CARGO_HOME"
    cat >> "$CARGO_HOME/config.toml" <<'EOF'
    [registry]
    global-credential-providers = ["cargo:token"]

    [source.crates-io]
    replace-with = "stepsecurity"

    [registries.stepsecurity]
    index = "sparse+https://registry.stepsecurity.io/rust/"
    EOF
    cat >> "$CARGO_HOME/credentials.toml" <<EOF
    [registries.stepsecurity]
    token = "${SS_REGISTRY_KEY}"
    EOF

- name: Build
  env:
    CARGO_HOME: ${{ runner.temp }}/cargo
  run: cargo build --locked

- name: Remove temporary Cargo home
  if: always()
  env:
    CARGO_HOME: ${{ runner.temp }}/cargo
  run: rm -rf "$CARGO_HOME"
```

Isolate client-created credential files in a job-scoped temporary directory and remove it with an
`if: always()` cleanup step.

### Egress and verification

When using `egress-policy: block`, allow `registry.stepsecurity.io` using the Harden Runner endpoint
syntax wherever the job connects directly to Secure Registry. Terraform jobs must also allow the
hosts that serve approved provider and module archives. Go jobs using direct checksum verification
must also allow `sum.golang.org`; never respond to blocked checksum traffic by disabling
verification. Begin with audit mode when the required destinations are not yet known, then move to a
complete block-mode allow-list.

For jobs that retrieve the key from BWS, the block-mode allow-list must also include the Bitwarden
service endpoints required by the pinned action. Identify them from Bitwarden's official
configuration and confirm them in Harden Runner audit telemetry.

After onboarding or changing the integration, run the relevant installation and confirm the expected
requests and outcomes in Secure Registry Policy Evaluations. For npm, verify tarball downloads as
well as metadata requests. Harden Runner egress telemetry and Secure Registry Policy Evaluations are
complementary evidence sources; neither proves the other integration path.

## Permission Management

All PR authors, including external contributors and authorized Windlass members, are responsible for
permission declarations in workflows they add or modify. Repository maintainers review those
declarations and implement the required controls; repository maintainers and Windlass security
owners administer protected settings and security exceptions within their respective scopes.

When adding or modifying workflows, all PR authors must:

1. **Explicit top-level permissions**: Set `permissions: {}` or minimal read-only permissions at the
   workflow level. This establishes a secure default that prevents accidental privilege escalation.

2. **Job-level elevation**: Grant additional permissions at the job level only when required:
   - `id-token: write`: Required for OIDC token generation
   - `attestations: write`: Required for artifact attestations
   - `artifact-metadata: write`: Required to upload storage records to the organization's linked
     artifacts page
   - `packages: write`: Required for container registry pushes
   - `pull-requests: write`: Required for PR comments
   - `security-events: write`: Required for SARIF/code-scanning uploads

   Example:

   ```yaml
   name: CI

   # Minimal permissions at top level
   permissions:
     contents: read

   jobs:
     build:
       runs-on: ubuntu-latest
       # Inherits top-level permissions (read-only)
       steps:
         - name: Harden the runner (Audit all outbound calls)
           uses: step-security/harden-runner@dc2769abcc0fcfbadfc1df54081c1608579ef6b2 # v2.22.2
           with:
             egress-policy: audit

         - name: Checkout
           uses: actions/checkout@de0fac2e4500dabe0009e67214ff5f5447ce83dd # v6.0.2

     release:
       runs-on: ubuntu-latest
       # Elevated permissions only for this job
       permissions:
         contents: read
         id-token: write # Required for OIDC
         attestations: write # Required for attestations
         artifact-metadata: write # Required for linked artifact storage records
         packages: write # Required for GHCR
       steps:
         - name: Harden the runner (Audit all outbound calls)
           uses: step-security/harden-runner@dc2769abcc0fcfbadfc1df54081c1608579ef6b2 # v2.22.2
           with:
             egress-policy: audit

         - name: Checkout
           uses: actions/checkout@de0fac2e4500dabe0009e67214ff5f5447ce83dd # v6.0.2
   ```

3. **Environment protection**: Production deployments must use protected environments with:
   - Required reviewers for approval
   - Deployment branch policies
   - Wait timers where appropriate

## OIDC and Cloud Authentication

Use OpenID Connect (OIDC) for authentication to cloud providers instead of long-lived credentials
stored as GitHub secrets. OIDC credentials are short-lived, scoped to the workflow identity, and
controlled by provider-side trust policies.

Supported providers:

- AWS: `aws-actions/configure-aws-credentials`
- Azure: `azure/login`
- Google Cloud: `google-github-actions/auth`

### AWS OIDC Example

```yaml
permissions:
  id-token: write
  contents: read

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@de0fac2e4500dabe0009e67214ff5f5447ce83dd # v6.0.2

      - name: Configure AWS credentials
        uses: aws-actions/configure-aws-credentials@e3dd6a429c905ace6919b0a7664b96b2b5dc3c81 # v4.0.2
        with:
          role-to-assume: arn:aws:iam::123456789012:role/github-deploy-role
          aws-region: us-east-1

      - name: Deploy
        run: aws s3 sync ./dist s3://my-bucket/
```

## Release Artifact Integrity

Release artifact provenance, SBOM attestations, linked artifacts uploads, and artifact verification
commands are documented in [Artifact Attestations](./artifact-attestations.md).

Use this workflow hardening guide for GitHub Actions permissions, SHA-pinning, runner security, and
OIDC configuration. Use the artifact attestation guide for release artifact signing and verification
requirements.

## References

### GitHub Security

- [GitHub Reusable Workflows](https://docs.github.com/en/actions/sharing-automations/reusing-workflows)
- [GitHub Actions Security Hardening](https://docs.github.com/en/actions/security-guides/security-hardening-for-github-actions)
- [OIDC in GitHub Actions](https://docs.github.com/en/actions/security-guides/security-hardening-your-deployments/configuring-openid-connect-in-cloud-providers)
- [Reusable Workflows: Supported keywords for jobs that call a reusable workflow](https://docs.github.com/en/actions/reference/workflows-and-actions/reusable-workflows#supported-keywords-for-jobs-that-call-a-reusable-workflow)
- [GitHub-hosted runners](https://docs.github.com/en/actions/concepts/runners/github-hosted-runners)
- [How reusable workflows use runners](https://docs.github.com/en/actions/reference/workflows-and-actions/reusable-workflows#how-reusable-workflows-use-runners)

### Bitwarden Secrets Manager

- [GitHub Actions integration](https://bitwarden.com/help/github-actions-integration.md)
- [Bitwarden Secrets Manager action v3.0.1 README](https://github.com/bitwarden/sm-action/blob/v3.0.1/README.md)

### Step Security

- [Step Security - Admin Experience](https://docs.stepsecurity.io/admin-experience)
- [Step Security - Security Engineer Experience](https://docs.stepsecurity.io/security-engineer-experience)
- [Step Security - Harden-Runner](https://docs.stepsecurity.io/harden-runner)
- [Step Security - Secure Workflow](https://app.stepsecurity.io/secureworkflow)
- [StepSecurity Maintained Actions](https://docs.stepsecurity.io/github-actions/actions/stepsecurity-maintained-actions)
- [Replacing third-party actions with StepSecurity Maintained Actions via automated pull requests](https://www.stepsecurity.io/blog/replace-third-party-actions-with-stepsecurity-maintained-actions-via-automated-pull-requests)
- [StepSecurity Action Advisor](https://app.stepsecurity.io/action-advisor?tab=maintained)
- [Harden-Runner Policy Store](https://docs.stepsecurity.io/github-actions/harden-runner/policy-store)
- [Fix a blocked endpoint in your workflow](https://docs.stepsecurity.io/start-here/guides/how-to-fix-a-blocked-endpoint-in-your-workflow)
- [Harden Runner auto-detects cache endpoints (reusable workflows)](https://www.stepsecurity.io/blog/harden-runner-github-action-now-auto-detects-cache-endpoints)
- [Secure Registry Setup Guide](https://docs.stepsecurity.io/packages/secure-registry/setup-guide)
- [StepSecurity Dev Machine Guard Package Config Policies](https://docs.stepsecurity.io/developer-machines/device-policy/policies)
- [Secure Registry Community Tier coverage and limitations](https://docs.stepsecurity.io/packages/secure-registry/community-tier/coverage-and-limitations)
