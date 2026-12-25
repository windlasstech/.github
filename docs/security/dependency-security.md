# Dependency Security

> [!NOTE]  
> This page is part of the Windlass organization security policy. Start with
> [SECURITY.md](../../SECURITY.md).

## Audience and Access Model

This page applies the
[organization-wide audience and access model](../../SECURITY.md#audience-and-access-model) to
dependency security. Contribution access is separate from build and administrative access:

- **External contributors** may propose dependency manifests and lockfiles through the
  [external contributor path](../../CONTRIBUTING.md#external-contributor-path). They receive no
  StepSecurity dashboard access, BWS access, Secure Registry API keys, or other organization
  secrets. The ability to contribute a dependency change does not grant access to the systems or
  credentials used to build or verify it.
- **Authorized Windlass members** use local BWS-backed fnox on authorized-member machines only when
  explicitly provisioned. Organization membership alone does not grant that access.
- **Repository maintainers** configure package-manager clients and repository routing, review
  manifests and lockfiles, and verify Secure Registry Policy Evaluations. These responsibilities do
  not transfer central policy or key ownership.
- **Windlass security owners** own central Secure Registry policy in the StepSecurity dashboard and
  the shared registry-key lifecycle in BWS, including issuance, rotation, canonical storage, and
  access decisions.
- **Trusted Windlass-managed CI jobs** are the only GitHub Actions jobs that receive the dedicated
  CI machine-account credential for registry-key retrieval. Existing trusted-job and job-scoped
  secret controls apply, and untrusted pull-request jobs receive no registry credential.

All projects must commit dependency lockfiles to version control to ensure reproducible builds and
enable security auditing.

## Dependency Defense Overview

Dependency security uses layered controls so each tool covers a different point in the lifecycle:

| Control               | Timing                          | Scope                                         | Primary outcome                                           |
| :-------------------- | :------------------------------ | :-------------------------------------------- | :-------------------------------------------------------- |
| **Lockfiles**         | During development and build    | Resolved dependency graph                     | Reproducible builds and reviewable diffs                  |
| **Secure Registry**   | Package resolution and download | Supported requests routed through the service | Enforces registry policies and records policy evaluations |
| **Dependabot**        | Continuous and scheduled        | Existing dependency versions                  | Update PRs for vulnerable or stale packages               |
| **Cooldowns**         | Before version update PRs       | Newly published versions                      | Time for malicious releases to be detected                |
| **Dependency Review** | Pull request                    | Newly changed dependencies                    | Blocks vulnerable or non-compliant additions              |
| **OSV Scanner**       | Pull request and schedule       | Full dependency tree                          | Finds known vulnerabilities across projects               |

## Lockfile Requirements

| Ecosystem    | Lockfile                                     | Commit Required |
| ------------ | -------------------------------------------- | --------------- |
| Rust/Cargo   | `Cargo.lock`                                 | ✅ Yes          |
| Node.js/npm  | `package-lock.json`                          | ✅ Yes          |
| Node.js/Yarn | `yarn.lock`                                  | ✅ Yes          |
| Node.js/pnpm | `pnpm-lock.yaml`                             | ✅ Yes          |
| Bun          | `bun.lock`                                   | ✅ Yes          |
| Python/pip   | `requirements.txt` (pinned) or `poetry.lock` | ✅ Yes          |
| Go           | `go.sum`                                     | ✅ Yes          |
| Java/Maven   | `pom.xml` (with versions)                    | ✅ Yes          |
| Java/Gradle  | `gradle.lockfile`                            | ✅ Yes          |
| Ruby         | `Gemfile.lock`                               | ✅ Yes          |

## Dependency Update Automation

- Use Dependabot or Renovate to automatically update dependencies
- Security updates should be applied immediately
- Major version updates require review and testing

Repositories adopting gated automatic merging of routine Dependabot version updates can use the
[Dependabot auto-merge reusable workflow](../../README.md#dependabot-auto-merge-reusable-workflow).
It accepts only declared minor/patch dependency-file changes, excludes packages matched by the
consumer's `excluded-dependency-prefixes` (for example, trust-base packages) and alert-associated
security updates, and retains required checks and human code-owner review for all other paths. This
automation does not change the immediate-review requirement for security updates.

### Dependabot Cooldown Configuration

Cooldown periods delay version update PRs to allow community vetting of new releases. This mitigates
supply chain attacks by providing time for malicious packages to be detected and yanked before
adoption.

**Organization baseline: a uniform 7-day minimum release age across all ecosystems.** This is a
floor, not a target — the longer windows in the table below remain recommended where listed. The
baseline is a deliberate conservative choice — OpenSSF guidance suggests ~3 days and several package
managers default to 1 day — and it satisfies the Semgrep cooldown rules, which all require at least
7 days. SemVer-major updates use 14 days as an explicit organizational choice.

> [!NOTE]  
> Security updates bypass cooldowns and are created immediately. Cooldowns apply only to version
> updates.

#### Ecosystem-Specific Recommendations

| Ecosystem                 | Patch     | Minor      | Major      | Rationale                                                                        |
| :------------------------ | :-------- | :--------- | :--------- | :------------------------------------------------------------------------------- |
| **GitHub Actions**        | N/A       | N/A        | N/A        | `default-days: 7`; SemVer cooldown not supported. SHA-pinning mitigates risk     |
| **NPM/Bun (Production)**  | 7 days    | 7-14 days  | 21-30 days | Aligns with the install-time release-age gate and the Semgrep 7-day baseline     |
| **NPM/Bun (Development)** | 7 days    | 7 days     | 14 days    | Same 7-day floor as production; dev dependencies get no shorter window           |
| **Rust/Cargo**            | 7 days    | 14-21 days | 30-60 days | Stricter SemVer compliance allows longer vetting; Cargo.lock provides safety net |
| **Python/pip**            | 7-14 days | 14-21 days | 21-30 days | PyPI has slower yank response; conservative approach recommended                 |
| **Go**                    | 7 days    | 7-14 days  | 14-21 days | Go modules are immutable; supply chain attacks less common but possible          |

> [!IMPORTANT]  
> SemVer-based cooldown (`semver-major-days`, `semver-minor-days`, `semver-patch-days`) is only
> supported by package ecosystems that use Semantic Versioning. Ecosystems like **GitHub Actions**,
> **Docker**, **Terraform**, and **Bazel** only support `default-days`.

#### SemVer Cooldown Support by Ecosystem

| Support                   | Ecosystems                                                                                                                                                      |
| :------------------------ | :-------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **SemVer + default-days** | `bundler`, `bun`, `cargo`, `composer`, `dotnet_sdk`, `elm`, `gomod`, `gradle`, `hex`, `julia`, `maven`, `npm`, `nuget`, `opentofu`, `pip`, `pub`, `swift`, `uv` |
| **default-days only**     | `bazel`, `devcontainers`, `docker`, `docker_compose`, `github-actions`, `gitsubmodule`, `helm`, `terraform`                                                     |

#### Cooldown Rationale

**Why cooldowns matter:**

- Most malicious packages are detected within 24-72 hours of publication
- 7-day cooldown provides comfortable safety margin for community detection
- Organizations with cooldowns were not exposed during major incidents (e.g., Nx, xz utils backdoor)

**SemVer-specific delays:**

- **Patch (z in x.y.z)**: Bug fixes only; shortest cooldown acceptable
- **Minor (y in x.y.z)**: New features; moderate cooldown for API stability verification
- **Major (x in x.y.z)**: Breaking changes; longest cooldown for migration planning and community
  feedback

#### Rust-Specific Considerations

The Rust ecosystem has unique characteristics affecting cooldown strategy:

1. **Strict SemVer Compliance**: Cargo enforces SemVer strictly. Minor updates are generally safer
   than in npm, but the community tends toward conservatism.

2. **Cargo Yank Mechanism**: Yanked crates remain available for existing `Cargo.lock` but prevent
   new adoption. Cooldowns work synergistically: malicious versions can be yanked before PRs are
   created.

3. **Recent Attack Patterns** (March 2026): Five malicious crates (`chrono_anchor`, `dnp3times`,
   etc.) targeted CI/CD environments to exfiltrate `.env` files. Cooldowns provide critical
   detection window.

4. **Cargo.lock Pinning**: Unlike npm, Cargo.lock should always be committed. This creates natural
   review gates that complement cooldowns.

#### Example Configuration

```yaml
# dependabot.yml - Production-grade Rust project
version: 2
updates:
  - package-ecosystem: "cargo"
    directory: "/"
    schedule:
      interval: "weekly"
      day: "tuesday"
    cooldown:
      default-days: 7
      semver-major-days: 30
      semver-minor-days: 14
      semver-patch-days: 7
    groups:
      patch-updates:
        patterns: ["*"]
        update-types: ["patch"]
    reviewers:
      - "windlass-tech/security-team"
```

#### Install-Time Release-Age Gates

Dependabot cooldowns only delay update PRs; several package managers can also block installation of
too-recent versions directly. Configure both so an update bot never proposes a version the installer
would refuse: the install-time gate matches the bot's baseline window (`default-days` and the
minor/patch cooldowns, 7 days). The gate must never exceed the bot's cooldown; a repository choosing
a longer window from the ranges above simply makes the bot more conservative than the gate, which is
safe. SemVer-major cooldowns longer than 7 days are a review and migration-planning delay, not a
release-age gate, and need no installer equivalent.

| Ecosystem  | File                         | Setting                       | Org value  | Units             |
| :--------- | :--------------------------- | :---------------------------- | :--------- | :---------------- |
| Bun        | `bunfig.toml`                | `[install].minimumReleaseAge` | `604800`   | seconds           |
| Bundler    | `Gemfile` (per source)       | `cooldown`                    | `7`        | days              |
| npm        | `.npmrc`                     | `min-release-age`             | `7`        | days              |
| pnpm       | `pnpm-workspace.yaml`        | `minimumReleaseAge`           | `10080`    | minutes           |
| Poetry     | `poetry.toml`                | `[solver].min-release-age`    | `7`        | days              |
| uv         | `pyproject.toml` `[tool.uv]` | `exclude-newer`               | `"7 days"` | relative duration |
| Yarn Berry | `.yarnrc.yml`                | `npmMinimalAgeGate`           | `"7d"`     | duration string   |

On the bot side, Renovate repositories set `minimumReleaseAge: "7 days"` as the equivalent of
Dependabot's cooldown; it delays update PRs but does not gate installation.

Unlike Dependabot, install-time gates also delay urgent security fixes. Every gate must ship with a
documented, narrow exception path for emergency patches — Bun package/exact-version exceptions, pnpm
`minimumReleaseAgeExclude`, uv `exclude-newer-package`, Poetry `min-release-age-exclude`, Yarn
`npmPreapprovedPackages`; where a manager offers no per-package exception (for example npm), the
emergency path is a reviewed config change that is reverted immediately after the hotfix lands
(Renovate needs no installer exception because it is a bot, not an install-time gate). Exceptions
must be approved by a maintainer, scoped to a specific package and version where the mechanism
allows, and time-boxed. Note that Poetry's `min-release-age-exclude` exempts every version of the
package rather than one release, so for package-wide exceptions the recorded removal date is the
only version control — keep those windows especially short. These exceptions do not expire on their
own: the approving maintainer must record a removal date (for example in the PR or issue that
introduced the exception) and delete the entry once the fixed release has aged past the gate. Never
disable a gate globally to land a hotfix.

pip, Cargo, Go modules, Maven/Gradle, NuGet, and Composer have no native release-age gate (Python
repositories using uv are covered by the gate above). For repositories in those ecosystems,
compensate with the Dependabot cooldown above plus lockfile diff review, Dependency Review and OSV
Scanner gates, and [Secure Registry](#secure-registry) where supported. The registry control is
additive and does not replace any of these controls.

### Additional Supply Chain Defenses

Combine cooldowns with:

- **`cargo-audit`**: Scan for known vulnerabilities in `Cargo.lock`
- **`cargo-vet`**: Establish trust relationships for dependencies
- **Dependency review workflows**: Require human review for new dependencies
- **Lockfile verification**: Always review `Cargo.lock`/`package-lock.json` diffs in PRs

## Secure Registry

Windlass security owners must manage StepSecurity Secure Registry policies centrally in the
StepSecurity dashboard. Windlass security owners must define per-ecosystem controls, cooldown
periods, exemptions, block lists, and registry-specific settings. Control availability differs by
ecosystem; consult the current official policy documentation before assuming that a control applies
to a particular registry.

Repositories must route supported package resolution and downloads through Secure Registry. A saved
dashboard policy is not sufficient: Secure Registry evaluates only requests that reach the service.

### Policy Scope and Exceptions

Depending on ecosystem availability, Secure Registry controls include Cooldown Period, Compromised
Packages, Custom Block List, Released Tags Only for Go, and Typosquatting Protection. Registry
Settings separately control behavior such as download URL rewriting and client-facing block
messages.

These controls operate independently:

- A cooldown exemption bypasses only the cooldown check. Compromised-package checks, custom block
  lists, typosquatting protection, and other enabled controls still apply.
- Prefer exact-version cooldown exemptions for urgent fixes over package-wide exemptions. An
  automatic security-fix exemption likewise applies only to the registry cooldown.
- A registry cooldown exemption does not waive a package manager's install-time release-age gate,
  lockfile review, Dependency Review, testing, or other repository requirements.
- Go Released Tags Only can reject commit hashes, branch names, and pseudo-versions. Roll out this
  restriction carefully because dependencies without published release tags can break builds.
- Typosquatting whitelist entries exempt exact package names from that check only.

Secure Registry cooldowns supplement the Dependabot cooldowns and install-time release-age gates
above. They do not replace or relax the organization baseline.

### Repository Integration Responsibilities

Windlass security owners must centrally manage organization-level dashboard policies. Manage the
shared Secure Registry API key in BWS under the name `STEPSECURITY_REGISTRY_KEY`. Use one common API
key for every Secure Registry-supported ecosystem. Repository maintainers must complete the
repository/client integration for every supported ecosystem in use; they do not need to configure
dashboard policies or register duplicate Secure Registry API-key credentials in GitHub:

Trusted Windlass-managed CI jobs must use a dedicated machine account with read-only access only to
the dedicated Windlass registry project `20977823-c2c1-4665-91c2-b52a011ab6be`, which contains
`STEPSECURITY_REGISTRY_KEY`. The native GitHub secret `BWS_ACCESS_TOKEN` must store only that
machine account's CI bootstrap token at the appropriate organization, repository, or environment
scope. It must not contain a copy of the registry API key and must never be a local
authorized-member token.

All supported ecosystems can use the same CI/CD authentication and source-attribution pattern.
Official npm CI examples illustrate this shared pattern rather than an npm-only limitation.
Package-manager registry configuration is ecosystem-specific.

1. Follow the ecosystem-specific
   [Secure Registry Setup Guide](https://docs.stepsecurity.io/packages/secure-registry/setup-guide)
   for human-readable instructions. AI agents should use the
   [agent-instruction Markdown version](https://docs.stepsecurity.io/packages/secure-registry/setup-guide.md?displayAgentInstructions=true&markdownSource=page-action).
   Do not reuse one ecosystem's configuration for another.
2. Choose the applicable integration path:
   - For an artifact repository manager, configure its remote repository to use Secure Registry as
     the upstream and avoid changing client-facing configuration where the integration supports it.
   - For direct integration, configure the package manager with the registry URL, tenant username,
     and shared API key described in the Setup Guide. For manual GitHub Actions jobs in any
     supported ecosystem that require an API key, retrieve `STEPSECURITY_REGISTRY_KEY` from BWS
     using the pattern in
     [Workflow Hardening](./workflow-hardening.md#secure-registry-in-github-actions), not a GitHub
     registry-key secret or a key copied from the dashboard.
3. Never commit the raw API key. Do not store duplicate Secure Registry API-key values in GitHub
   Organization, repository, or environment secrets or in repository variables. Repository
   maintainers must configure authorized clients to retrieve `STEPSECURITY_REGISTRY_KEY` from BWS.
   Trusted Windlass-managed CI jobs must retrieve the key from BWS at runtime. BWS read access to
   the dedicated registry project and the GitHub scope of `BWS_ACCESS_TOKEN` together control
   availability. Local fnox resolves the key by its BWS key name, while the GitHub Action retrieves
   it by secret UUID. If an explicitly provisioned authorized Windlass member cannot access the key,
   or a trusted Windlass-managed CI job cannot retrieve it, escalate the access failure to Windlass
   security owners for the required access rather than registering a replacement. External
   contributors must not seek duplicate credentials; their access remains limited to the
   [external contributor path](../../CONTRIBUTING.md#external-contributor-path). Windlass security
   owners must manage primary and secondary key issuance and rotation, and their canonical values
   must be maintained in BWS. On authorized-member machines, use the BWS-backed fnox flow in
   [Secrets Management: Inject Secrets for Local Commands](./secrets-management.md#inject-secrets-for-local-commands).
   Do not place the raw key into literal `.npmrc` or `.env` values, scripts, shell history, or
   manual environment assignments. Artifact repository managers and non-GitHub service clients must
   use the protected credential facility described in the Setup Guide.
4. Where egress filtering is used, allow `registry.stepsecurity.io` for clients or artifact
   repository managers that connect directly to Secure Registry. Allow Terraform archive hosts
   separately as described below.
5. Distinguish upstream optional attribution from the mandatory Windlass local-device rule:
   - StepSecurity keeps source attribution optional for client operation: without an identifier,
     requests can still work but have no configured source identifier. On every explicitly
     provisioned authorized-member machine, Windlass nevertheless requires the runtime registry
     credential to be `<raw-key>::dev:<STEPSEC_DEVICE_ID>`. BWS retains only the unsuffixed
     `STEPSECURITY_REGISTRY_KEY`. Derive and deliver the suffixed value only through
     [Secrets Management: Bind Credentials to the Approved Device](./secrets-management.md#bind-credentials-to-the-approved-device);
     never manually assign, export, or persist the raw or suffixed credential. Use the exact Device
     ID reported for the approved
     [Developer Machine](https://docs.stepsecurity.io/developer-machines/devices), including a
     configured `STEPSEC_DEVICE_ID` override; do not assume that the hardware serial is the ID. The
     nonsecret Device ID may be registered in the per-user shell startup or user environment so
     later shells inherit it; this does not authorize persisting the raw or combined credential.
   - This attribution is not device authentication. It does not enroll a device, prove device
     possession, or replace registry API-key authentication, the per-device BWS machine account and
     bootstrap token, or fnox trust controls.
   - Trusted GitHub Actions jobs retain the distinct documented `gha:` run identifier in
     [Workflow Hardening](./workflow-hardening.md#secure-registry-in-github-actions), not a local
     Device ID. The Windlass local requirement neither removes upstream optionality nor changes CI
     attribution.
   - Do not use
     [StepSecurity Dev Machine Guard Package Config Policies](https://docs.stepsecurity.io/developer-machines/device-policy/policies)
     for this local policy. They write real suffixed credentials to `~/.npmrc` or `~/.netrc`
     (`_netrc` on Windows), contrary to the Windlass process-only credential requirement. Device
     identity may supply attribution, but these package-config policies are not an approved secret
     delivery mechanism.

### Local Client Integration

These requirements apply to explicitly provisioned authorized-member machines. Follow the detailed
npm, pnpm, and Bun instructions and fnox trust boundaries in
[Secrets Management: Bind Credentials to the Approved Device](./secrets-management.md#bind-credentials-to-the-approved-device).
Secure Registry uses the fixed host `registry.stepsecurity.io`; its endpoints do not vary by device
or account. Use the fixed ecosystem-specific values in
[Package Manager Configuration: Secure Registry endpoints](./package-manager-configuration.md#secure-registry-endpoints).
Obtain the tenant username and credential placement from the authenticated in-app
[Secure Registry Setup Guide](https://docs.stepsecurity.io/packages/secure-registry/setup-guide).
Use standard client documentation only for client-specific configuration mechanics, not for Secure
Registry endpoints or credential placement. Do not reuse one ecosystem's configuration as a
universal integration. Do not force Secure Registry selection through committed project
configuration. External contributors without the per-user configuration below retain their normal
public sources, and any existing project-level override must not defeat that behavior.

Use the client-specific mechanisms below with the approved fnox flow for the exact client and
version. Repeat the applicable [Verification and Audit](#verification-and-audit) checks after any
client, OS, routing, or credential-delivery change.

In the URL-userinfo rows, `<encoded-dev-id>` means the percent-encoded form of the complete
`dev:<STEPSEC_DEVICE_ID>` identifier, so the password is `<raw-key>::<encoded-dev-id>`.
Percent-encode identifier components required by the URL userinfo component; do not persist the
resulting URL. Outside URL userinfo, the runtime password remains the literal
`<raw-key>::dev:<STEPSEC_DEVICE_ID>`. Do not URL-encode Bearer-token values, including Cargo and
Terraform tokens.

Choose credential delivery by authentication scheme using
[Secrets Management: Default credential proxy with sandbox](./secrets-management.md#default-credential-proxy-with-sandbox).
Proxy plus sandbox is the default whenever the client sends a literal placeholder in a supported
header or query parameter. Use exec only when proxy cannot represent the credential or is
incompatible with the client. Exec-only adapters follow the composition and persistence rules in
[Secrets Management: Fallback process-scoped exec](./secrets-management.md#fallback-process-scoped-exec).
The detailed client procedures linked below are the canonical instructions.

| Client                                                                                                                     | Delivery model and canonical guidance                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |
| :------------------------------------------------------------------------------------------------------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [npm](https://docs.npmjs.com/cli/v11/configuring-npm/npmrc)                                                                | Per-user `~/.npmrc`; proxy+sandbox by default. Follow [Configure npm and Bun](./package-manager-configuration.md#configure-npm-and-bun). External contributors retain the public registry.                                                                                                                                                                                                                                                                                                               |
| [Bun](https://bun.com/docs/pm/npmrc)                                                                                       | Per-user `~/.npmrc`; proxy+sandbox by default. Follow [Configure npm and Bun](./package-manager-configuration.md#configure-npm-and-bun). External contributors retain the public registry.                                                                                                                                                                                                                                                                                                               |
| [pnpm](https://pnpm.io/npmrc)                                                                                              | Trusted per-user `auth.ini`; proxy+sandbox by default. Follow [Configure pnpm](./package-manager-configuration.md#configure-pnpm). External contributors retain the public registry.                                                                                                                                                                                                                                                                                                                     |
| PyPI: [pip](https://pip.pypa.io/en/stable/topics/authentication/) / [uv](https://docs.astral.sh/uv/reference/environment/) | Exec-only for URL-userinfo credentials. Follow [Configure uv](./package-manager-configuration.md#configure-uv) for the process-only adapter and persistence boundary. External contributors retain PyPI.                                                                                                                                                                                                                                                                                                 |
| [Maven](https://maven.apache.org/settings.html)                                                                            | Per-user `${user.home}/.m2/settings.xml` for nonsecret mirror/repository configuration and `${env.NAME}` placeholders. Do not put the protected registry in project configuration or a literal password in any settings file.                                                                                                                                                                                                                                                                            |
| [Gradle](https://docs.gradle.org/current/userguide/build_environment.html)                                                 | Reviewed per-user init scripts in `GRADLE_USER_HOME` for registry routing and lazy environment providers or fnox-provided process values. Treat init scripts as executable code; do not put the protected registry or literal credentials in project configuration. Review [configuration-cache security](https://docs.gradle.org/current/userguide/configuration_cache.html) and test retained state with a synthetic secret.                                                                           |
| [NuGet/.NET](https://learn.microsoft.com/en-us/nuget/consume-packages/consuming-packages-authenticated-feeds)              | User-level `NuGet.Config` for protected sources and process `NuGetPackageSourceCredentials_<source>` with the exact source name or `%NAME%` environment macros. Do not add the protected source to repository configuration or put a literal password in `ClearTextPassword`.                                                                                                                                                                                                                            |
| [Go](https://go.dev/ref/mod)                                                                                               | Exec-only for URL-userinfo credentials. Follow [Configure Go](./package-manager-configuration.md#configure-go) for the process-only adapter and persistence boundary. External contributors retain the default module proxy.                                                                                                                                                                                                                                                                             |
| RubyGems / [Bundler](https://bundler.io/man/bundle-config.1.html)                                                          | Exec-only for Basic-auth credentials: use a fnox-provided process `BUNDLE_<HOST>` with Bundler's documented host mapping. Never persist credentials with `bundle config`. [RubyGems `GEM_HOST_API_KEY`](https://guides.rubygems.org/environment-variables/) is push-only, not a Bundler read integration.                                                                                                                                                                                                |
| [Cargo](https://doc.rust-lang.org/cargo/reference/registry-authentication.html)                                            | Per-user `$CARGO_HOME/config.toml`; proxy+sandbox by default for Bearer credentials. Follow [Configure Cargo](./package-manager-configuration.md#configure-cargo). External contributors retain crates.io.                                                                                                                                                                                                                                                                                               |
| Packagist / [Composer](https://getcomposer.org/doc/articles/authentication-for-private-packages.md)                        | Per-user `$COMPOSER_HOME/config.json` for protected repository routing, not project `composer.json`. Exec-only for HTTP Basic: fnox supplies process `COMPOSER_AUTH` with the approved host and runtime suffixed password. No `composer config -g` secret or persistent `auth.json` credential.                                                                                                                                                                                                          |
| [Terraform](https://developer.hashicorp.com/terraform/cli/config/config-file)                                              | Per-user `~/.terraformrc` on non-Windows or `%APPDATA%\terraform.rc` on Windows for the Setup Guide's services block. Proxy+sandbox by default with `env = "TF_TOKEN_registry_terraform_io"`. Before invoking Terraform, verify `STEPSEC_DEVICE_ID` against the resolved `device_id`, then append `::dev:${STEPSEC_DEVICE_ID}` to the generated placeholder in the proxy child, never to the raw key. No `credentials` block or token file; do not URL-encode the token. Terraform support remains Beta. |

Use exec only when proxy cannot be used: the client applies Basic/base64 or another transformation
that removes the literal placeholder, the credential must be constructed in URL userinfo, the URL
path, or a request body, or the client cannot use the fnox proxy and CA settings. Do not select exec
merely because a client is outside the npm ecosystem. For every proxy-compatible client, verify
placeholder injection for the exact client version and authentication scheme across metadata and
download requests as part of [Verification and Audit](#verification-and-audit). **Never assume proxy
compatibility** from support for standard proxy variables or another client's result.

Exec exposes the actual raw registry key to the selected adapter, which constructs the required
runtime credential in memory. The adapter, client, and their descendants can read or disclose the
resulting credential, so run only reviewed, trusted commands and do not expose it to untrusted
lifecycle scripts.

### Ecosystem-Specific Routing Requirements

For cross-ecosystem GitHub Actions integration, configuration examples, and Harden Runner
requirements, see
[Workflow Hardening: Secure Registry in GitHub Actions](./workflow-hardening.md#secure-registry-in-github-actions).

#### npm

Keep Tarball URL Rewriting enabled in the organization registry settings. Without it, absolute
tarball URLs in npm metadata can send the actual download directly to the public npm registry,
bypassing Secure Registry and its Policy Evaluations. Verify download entries, not just metadata
requests.

When an explicitly provisioned authorized Windlass member requires npm authentication locally, that
member must use the BWS-backed fnox configuration in
[Secrets Management: Inject Secrets for Local Commands](./secrets-management.md#inject-secrets-for-local-commands).
Do not place literal tokens in `.npmrc` or inject them into a persistent shell environment.

#### Packagist (PHP)

- Keep Dist URL Rewriting enabled so dist archives pass through Secure Registry.
- For local direct integrations, configure Secure Registry and disable the default `packagist.org`
  repository only in the authorized user's `$COMPOSER_HOME/config.json`, not in committed
  `composer.json` configuration. External contributors without that user configuration retain
  Packagist. Apply the same routing through reviewed trusted configuration in CI and repository
  managers.
- Existing `composer.lock` files can retain original download hosts. After enabling Dist URL
  Rewriting, run `composer update` once within the existing constraints, review every version and
  URL change, and commit the reviewed lockfile. `composer update mirrors` does not perform this
  conversion.
- Secure Registry covers packages from `packagist.org`. Custom VCS repositories, forks, WordPress
  Packagist, Drupal repositories, and other separately declared sources do not pass through it
  unless the official documentation explicitly says otherwise.

#### Go

Leave `GOSUMDB` at its default and never set `GOSUMDB=off`. By default, the Go command verifies
modules directly against `sum.golang.org`, so verification stays intact and build runners must be
able to reach that host when checksum proxying is disabled. The optional **Proxy Checksum Database**
setting controls whether checksum-database traffic is routed through Secure Registry; it does not
enable or disable checksum verification. Leave this setting off unless build runners cannot reach
`sum.golang.org`; enable it for runners that cannot reach that host.

#### Terraform

- The Setup Guide currently labels Terraform support Beta and documents Terraform CLI with
  `registry.terraform.io`. OpenTofu, direct git modules, and modules from other registry hosts are
  outside that integration.
- Keep normal module and provider source addresses in Terraform configuration; configure the CLI
  service endpoints and credentials instead.
- Approved provider and module archives can download directly from their usual hosts, such as
  GitHub. Egress allow-lists must include those archive hosts in addition to
  `registry.stepsecurity.io`.
- In CI, use the documented CLI configuration and the `TF_TOKEN_registry_terraform_io`
  environment-variable path rather than writing the raw API key into workflow files.

### Verification and Audit

Repository maintainers must perform the following verification during initial onboarding and after
every routing, client-version, OS, credential-delivery, or attribution change. Record the evidence
for the exact client and version, and repeat every applicable check for the affected integration:

1. For a local client, record the applicable fixed endpoint from
   [Package Manager Configuration](./package-manager-configuration.md#secure-registry-endpoints),
   then review the authenticated in-app Secure Registry Setup Guide and record the tenant username,
   credential placement, and encoding requirements used. The public guide, agent instructions, and
   standard client documentation do not by themselves verify local credential placement.
2. Before using a real credential, run the exact fnox proxy or exec command and client with a
   synthetic invalid key and synthetic Device ID. Inspect effective configuration and persistent
   state for both the raw and suffixed synthetic markers. Confirm that only nonsecret routing and
   approved placeholders persist in repository and user configuration, credential files, shell
   profiles, scripts, logs, lockfiles, and client caches. Include every client-specific location
   above and Gradle configuration-cache entries; any synthetic-secret persistence fails the
   integration.
3. Confirm that `STEPSEC_DEVICE_ID` is provisioned with the exact resolved `device_id` before
   launching the credentialed client. This is a procedural identity check; do not claim that fnox
   `if_missing` or package-client placeholder behavior automatically enforces it. Upstream
   attribution optionality is not a reason to allow an unattributed Windlass local request.
4. Resolve package metadata and perform an actual package download or installation through the live
   approved Secure Registry.
5. Open
   [Policy Evaluations](https://docs.stepsecurity.io/packages/secure-registry/policy-evaluations)
   and filter by the expected ecosystem, package, and source. For an authorized-member machine,
   follow the source to the exact **Developer Machine** whose recorded Device ID matches the
   approved device. Confirm that every expected request has exactly `dev:<STEPSEC_DEVICE_ID>` for
   that device; a missing identifier, a different device, or a raw-key-only request fails
   verification.
6. Confirm that both metadata and applicable download requests appear and that their outcomes match
   the intended policy:
   - **Allowed**: no enabled blocking control matched.
   - **Modified**: a control changed the response, such as removing cooldown versions from metadata.
   - **Blocked**: a control prevented the requested package or version from being delivered.
   - **Skipped**: shown per control when that control was disabled or unavailable and was not
     evaluated.
7. Expand modified or blocked entries to confirm the applied control and reason.
8. Treat missing metadata or download entries, an unexpected source or outcome, a Developer Machine
   mismatch, incorrect `dev:` attribution, or any failed identity or persistence check as failed
   integration verification. Do not assume that a configured registry URL proves enforcement.
   **Installation success or a fnox injection audit entry alone is insufficient**: the former can
   bypass the registry, and the latter does not prove registry receipt, exact device attribution, or
   non-persistence.

Policy Evaluations provide registry-request evidence. They do not replace lockfile review,
Dependency Review, OSV Scanner, release provenance, SBOM attestations, or artifact verification.

## Dependency Review

The [Dependency Review Action](https://github.com/actions/dependency-review-action) scans pull
requests for vulnerable or non-compliant dependencies before they enter the codebase. It performs
diff-based analysis comparing dependencies in the PR head against the base, identifying changes that
introduce known vulnerabilities or license violations.

> [!NOTE]  
> Dependency Review is available for all public repositories. For private repositories, GitHub
> Advanced Security is required.

### Required Workflow Template

All repositories must implement Dependency Review with this hardened configuration:

```yaml
name: "Dependency Review"

permissions:
  contents: read

on:
  pull_request:
    paths-ignore:
      - "**.md"
      - "docs/**"
  merge_group:
    paths-ignore:
      - "**.md"
      - "docs/**"

jobs:
  dependency-review:
    runs-on: ubuntu-latest
    steps:
      - name: Harden the runner (Audit all outbound calls)
        uses: step-security/harden-runner@e14015d583714f6e62063499dc959a02595150a1 # v2.21.1
        with:
          egress-policy: audit

      - name: "Checkout Repository"
        uses: actions/checkout@de0fac2e4500dabe0009e67214ff5f5447ce83dd # v6.0.2
        with:
          persist-credentials: false

      - name: "Dependency Review"
        uses: actions/dependency-review-action@a1d282b36b6f3519aa1f3fc636f609c47dddb294 # v5.0.0
        with:
          config-file: "windlasstech/.github/.github/dependency-review-config.yml@main"
```

### Configuration Options

| Option                  | Type    | Description                                                         | Recommended                              |
| :---------------------- | :------ | :------------------------------------------------------------------ | :--------------------------------------- |
| `fail-on-severity`      | string  | Minimum severity to block PR: `low`, `moderate`, `high`, `critical` | `moderate`                               |
| `fail-on-scopes`        | string  | Scopes to check: `runtime`, `development`, `unknown`                | `development, runtime`                   |
| `allow-licenses`        | string  | Comma-separated allowed SPDX license IDs                            | See license policy below                 |
| `deny-licenses`         | string  | Comma-separated forbidden SPDX license IDs                          | Mutually exclusive with `allow-licenses` |
| `allow-ghsas`           | string  | GitHub Advisory IDs to temporarily allow                            | Document with justification              |
| `comment-summary-in-pr` | string  | PR comment mode: `always`, `on-failure`, `never`                    | `on-failure`                             |
| `warn-only`             | boolean | Log warnings without failing                                        | Use for phased rollout only              |

### Organization-Wide License Policy

Use an allow-list approach for license compliance. Reference a centralized configuration file:

```yaml
# In repository workflow
- name: "Dependency Review"
  uses: actions/dependency-review-action@a1d282b36b6f3519aa1f3fc636f609c47dddb294 # v5.0.0
  with:
    config-file: "windlasstech/.github/.github/dependency-review-config.yml@main"
```

**Standard allow-licenses list** (mirrors the centralized configuration):

```yaml
allow-licenses:
  # Permissive licenses with attribution requirements
  - MIT # MIT License - permissive, requires attribution
  - Apache-2.0 # Apache License 2.0 - permissive, patent protection
  - BSD-2-Clause # BSD 2-Clause "Simplified" - permissive
  - BSD-3-Clause # BSD 3-Clause "New" - permissive, no endorsement clause
  - ISC # ISC License - permissive, functionally equivalent to MIT
  - 0BSD # Zero-Clause BSD - permissive, no attribution required
  # Public domain dedications (no attribution required)
  - CC0-1.0 # Creative Commons Zero - public domain dedication
  - Unlicense # The Unlicense - public domain dedication (not "unlicensed")
  # Language-specific permissive licenses
  - Python-2.0 # Python Software Foundation License - permissive
  - PSF-2.0 # Python Software Foundation License 2.0 - permissive, GPL-compatible
  - PHP-3.01 # PHP License v3.01 - permissive
  - Ruby # Ruby License - permissive
  - LicenseRef-scancode-google-patent-license-golang # Google patent license for Go standard library dependencies (BSD-3-Clause + patent grant)
  # Source-available licenses (allowed only where their restrictions do not apply to our usage)
  - Elastic-2.0 # Elastic License 2.0 - source-available; restricts hosted/managed service offerings, circumventing license-key functionality, and removing licensing or copyright notices.
```

> [!NOTE]  
> License identifiers must be SPDX-compliant. For licenses detected as `OTHER`, use
> `LicenseRef-clearlydefined-OTHER` in allow/deny lists.

`LicenseRef-scancode-google-patent-license-golang` is allowed because Go toolchain dependencies such
as `golang.org/x/sys` and `golang.org/x/term` are licensed
`BSD-3-Clause AND LicenseRef-scancode-google-patent-license-golang`. The Google patent grant is a
permissive patent clause, not a restrictive license, so it must not block otherwise-compliant Go
dependencies.

`Elastic-2.0` is a source-available license, not a permissive open-source license. Before adopting
an `Elastic-2.0` dependency, verify that the intended use complies with its restrictions on managed
services, license-key functionality, and license or copyright notices. Inclusion in the global
allow-list does not establish compliance or waive those obligations.

#### Package-Scoped License Exemptions

When a package's detected license expression contains a false-positive `LicenseRef-*` but the
underlying licenses are all on the allow-list, exempt the **package** via
`allow-dependencies-licenses` instead of adding the `LicenseRef-*` to `allow-licenses`. Package
scoping keeps the policy tight: GitHub-internal identifiers such as `LicenseRef-bad-*` are unstable
and could appear on arbitrary packages, so widening the global allow-list for them would silently
weaken enforcement.

Current organization-wide exemptions in the centralized configuration:

| Package purl (all versions)                  | Reported expression                          | Rationale                                                                                                                           |
| :------------------------------------------- | :------------------------------------------- | :---------------------------------------------------------------------------------------------------------------------------------- |
| `pkg:golang/github.com/go-openapi/runtime`   | `LicenseRef-bad-apache-2.0-mit`              | Apache-2.0, but bundles the MIT-licensed `naoina/denco` router; both Apache-2.0 and MIT are allow-listed                            |
| `pkg:golang/github.com/sassoftware/relic/v8` | `Apache-2.0 AND LicenseRef-scancode-dco-1.1` | Apache-2.0; `ContributorAgreement.txt` embeds the DCO 1.1 text, which ScanCode classifies as a CLA document, not a software license |

Exemption policy:

- Prefer package-scoped `allow-dependencies-licenses` entries over widening `allow-licenses` for
  unstable or non-standard `LicenseRef-*` detections.
- Document the ground truth for each exemption (upstream `LICENSE` files, ScanCode LicenseDB
  classification) in a comment next to the entry.
- Leave versions unpinned (`purl` without `@version`) so future Dependabot bumps do not re-trip the
  check. Trade-off: a genuinely non-permissive license introduced in a future version of an exempted
  package would not be flagged. Re-review exemptions when upstream packaging changes.
- Because consumer repositories reference the centralized configuration via `@main`, every change to
  it takes effect organization-wide on merge; review exemption changes accordingly.

Exemptions are declared in the centralized configuration,
[`.github/dependency-review-config.yml`](../../.github/dependency-review-config.yml), using purl
format with a rationale comment per entry:

```yaml
allow-dependencies-licenses:
  # <package>: <why the detected expression is a false positive; upstream ground truth>
  - pkg:golang/github.com/go-openapi/runtime
  # <package>: <why the detected expression is a false positive; upstream ground truth>
  - pkg:golang/github.com/sassoftware/relic/v8
```

### Permissions Requirements

| Use Case                 | Required Permissions                     |
| :----------------------- | :--------------------------------------- |
| Basic vulnerability scan | `contents: read`                         |
| PR comments enabled      | `contents: read`, `pull-requests: write` |
| External config file     | `contents: read` + `external-repo-token` |

### Severity Levels

| Level        | Description                          | Recommended Action |
| :----------- | :----------------------------------- | :----------------- |
| **Critical** | Active exploitation or severe impact | Always fail        |
| **High**     | Significant security impact          | Fail in production |
| **Moderate** | Limited impact                       | Consider failing   |
| **Low**      | Minimal security risk                | Warn only          |

### Repository Ruleset Integration

Enforce Dependency Review across the organization using repository rulesets:

1. Navigate to **Organization Settings > Rules > Rulesets**
2. Create ruleset targeting all repositories
3. Add requirement: **Require status checks to pass**
4. Search for and select the `dependency-review` workflow

This ensures all PRs must pass dependency review before merging, regardless of individual repository
configuration.

### Common Pitfalls

| Pitfall                                                     | Solution                                              |
| :---------------------------------------------------------- | :---------------------------------------------------- |
| Missing `pull-requests: write` with `comment-summary-in-pr` | Add permission to workflow job                        |
| Internal packages fail license check                        | Add to `allow-dependencies-licenses` with purl format |
| Both `allow-licenses` and `deny-licenses` set               | Choose one approach; they are mutually exclusive      |
| External config in private repo fails                       | Provide `external-repo-token` with read access        |
| Action fails before dependency submission completes         | Use `retry-on-snapshot-warnings: true`                |

## OSV Scanner

The [OSV Scanner](https://google.github.io/osv-scanner/) workflow detects known vulnerabilities in
project dependencies using the Open Source Vulnerabilities database. It complements Dependency
Review by scanning the entire dependency tree, not just changed dependencies.

### Recommended Defaults

- `upload-sarif: true`: upload results to the repository's code scanning dashboard
- `fail-on-vuln: true`: fail the workflow when vulnerabilities are found
- `scan-args` defaulting to `--recursive ./` for automatic lockfile detection

Repository-specific overrides are supported:

- Set `upload-sarif: false` when SARIF upload should not be used for that repository
- Override `scan-args` for explicit lockfiles, generated dependency artifacts, or excluded paths
- Use `fail-on-vuln: false` only for short initial calibration, then restore the standard default of
  `true`

### Consumer Caller Example

```yaml
name: OSV Scanner PR
on:
  pull_request:
  merge_group:
permissions:
  contents: read
jobs:
  osv:
    permissions:
      actions: read
      contents: read
      security-events: write
    uses: windlasstech/.github/.github/workflows/osv-scanner-pr-reusable.yml@main
```

Windlass consumer repositories reference these reusable workflows by `@main` under the
[internal reusable workflow exception](./workflow-hardening.md#internal-reusable-workflows);
high-privilege consumers may pin a full-length commit SHA instead, and callers outside the Windlass
organization must do so.

The `.github` repository dogfoods both reusable workflows in its
[`osv-scanner-smoke.yml`](../../.github/workflows/osv-scanner-smoke.yml) workflow. Consult it as a
working reference consumer when wiring the PR diff scan and full scan into your own repository.

## References

### StepSecurity Secure Registry

- [Secure Registry Policy](https://docs.stepsecurity.io/packages/secure-registry/policy)
- [Secure Registry Setup Guide](https://docs.stepsecurity.io/packages/secure-registry/setup-guide)
- [Secure Registry Policy Evaluations](https://docs.stepsecurity.io/packages/secure-registry/policy-evaluations)

### Dependency Review

- [Dependency Review Action Repository](https://github.com/actions/dependency-review-action)
- [GitHub Dependency Review Documentation](https://docs.github.com/en/code-security/supply-chain-security/understanding-your-software-supply-chain/about-dependency-review)
- [SPDX License List](https://spdx.org/licenses/)
- [GitHub Advisory Database](https://github.com/advisories)

### OSV Scanner

- [OSV Scanner Documentation](https://google.github.io/osv-scanner/)
- [OSV Scanner Usage](https://google.github.io/osv-scanner/usage/)
- [OSV Scanner Source Scanning](https://google.github.io/osv-scanner/usage/scan-source)
- [OSV Scanner License Scanning](https://google.github.io/osv-scanner/usage/license-scanning/)
- [OSV Scanner Configuration](https://google.github.io/osv-scanner/configuration/)
- [OSV Scanner Output Formats](https://google.github.io/osv-scanner/output/)
- [OSV Scanner GitHub Action](https://google.github.io/osv-scanner/github-action/)
- [OSV Scanner Action Repository](https://github.com/google/osv-scanner-action)

### Dependency Cooldown

- [OpenSSF Concise Guide for Developing More Secure Software](https://best.openssf.org/Concise-Guide-for-Developing-More-Secure-Software.html)
- [GitHub Dependabot cooldown configuration](https://docs.github.com/en/code-security/dependabot/dependabot-version-updates/optimizing-pr-creation-version-updates)
- [Bun minimumReleaseAge](https://bun.com/docs/pm/cli/install#minimum-release-age)
- [pnpm minimumReleaseAge](https://pnpm.io/settings#minimumreleaseage)
- [Yarn npmMinimalAgeGate](https://yarnpkg.com/configuration/yarnrc#npmMinimalAgeGate)
- [uv dependency cooldowns](https://docs.astral.sh/uv/concepts/resolution/#dependency-cooldowns)
- [Poetry solver.min-release-age](https://python-poetry.org/docs/configuration/#solvermin-release-age)
- [Bundler cooldown configuration](https://bundler.io/v4.0/man/bundle-config.1.html)
- [Semgrep package-manager cooldown rules](https://github.com/semgrep/semgrep-rules/tree/develop/package_managers)

### Additional Resources

- [Rust Lockfile Guidelines](https://blog.rust-lang.org/2023/08/29/committing-lockfiles/)
