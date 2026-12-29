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
- **Authorized Windlass members** use Dev Machine Guard-managed settings for supported clients and
  per-user routing with the documented
  [BWS and fnox activation path](./secrets-management.md#activate-the-low-risk-secure-registry-key)
  for clients outside policy coverage.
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

## Dependency Defense in Depth

Dependency security applies **Defense in Depth** through complementary controls at different
lifecycle stages, reducing reliance on any single tool:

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
| Python/uv    | `uv.lock`                                    | ✅ Yes          |
| Terraform    | `.terraform.lock.hcl` (providers)            | ✅ Yes          |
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
>
> SemVer-based cooldown (`semver-major-days`, `semver-minor-days`, `semver-patch-days`) is only
> supported by package ecosystems that use Semantic Versioning. Ecosystems like **GitHub Actions**,
> **Docker**, **Terraform**, and **Bazel** only support `default-days`.

#### SemVer Cooldown Support by Ecosystem

| Support                   | Ecosystems                                                                                                                                                      |
| :------------------------ | :-------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **SemVer + default-days** | `bundler`, `bun`, `cargo`, `composer`, `dotnet_sdk`, `elm`, `gomod`, `gradle`, `hex`, `julia`, `maven`, `npm`, `nuget`, `opentofu`, `pip`, `pub`, `swift`, `uv` |
| **default-days only**     | `bazel`, `devcontainers`, `docker`, `docker_compose`, `github-actions`, `gitsubmodule`, `helm`, `terraform`                                                     |

#### Cooldown Rationale

##### Why cooldowns matter

- **Purpose and tradeoff:** Cooldowns are a first line of defense, not a guarantee. They delay
  adoption so researchers, registries and downstream users have time to identify and respond to
  malicious releases. The 7-day baseline balances exposure reduction against delayed routine feature
  and bug-fix updates. A longer delay still cannot eliminate long-tail risk and can unnecessarily
  postpone useful updates.
- **npm evidence:**
  [Tassio et al., _Hurry Up and Wait: Malware Detection Timelines and Minimum Release Age for npm_](https://doi.org/10.1145/3848003.3848013)
  measured publication-to-advisory-publication time as a proxy for detection. Among 226 malicious
  versions with usable publication timestamps, 50% had an advisory by approximately 18 hours and 69%
  by approximately 8 days; the download-weighted analysis reached 94.2% by approximately 8 days.
  Advisory publication can lag actual detection or removal. These findings make a 7-day baseline a
  defensible tradeoff close to the study's approximately 8-day download-weighted window, not a
  guarantee of safety.
- **PyPI evidence:**
  [PyRank's removal and quarantine dataset](https://pyrank.org/advisories/time-on-pypi/) compares
  advisory-associated package upload times with PyPI changelog events. As of 12026-12-26, it reports
  93.1% of recorded cases ending within 3 days and 95.7% within 7 days. These figures measure
  recorded removal or quarantine, not first detection, and do not establish how long malicious code
  was actually available or how quickly PyPI responded.
- **Reassessment:** Do not combine these different endpoints or generalize them across ecosystems.
  Attack and response practices change, and older samples may not represent current conditions.
  Review the baseline against current ecosystem data and incident experience. Cooldown remains one
  layer in the Defense in Depth strategy; no delay covers the entire long tail or replaces review,
  scanning and response controls.

##### SemVer-specific delays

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
      - "windlasstech/security-team"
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

Authorized devices and trusted CI must route supported package resolution and downloads through
Secure Registry. A saved dashboard policy is not sufficient: Secure Registry evaluates only requests
that reach the service.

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

Windlass security owners manage issuance and rotation of the shared key across ecosystems. Keep the
canonical unsuffixed `STEPSECURITY_REGISTRY_KEY` in Bitwarden Secrets Manager (BWS). Coordinate
changes across BWS, Dev Machine Guard policies, and manually configured clients. Verify each
affected route after rotation.

Repository maintainers must integrate each supported ecosystem without forcing protected sources on
external contributors. For direct local access, follow
[Local Client Integration](#local-client-integration). For an artifact repository manager, configure
Secure Registry as its upstream and use its protected credential facility. Allow
`registry.stepsecurity.io` for direct connections and [Terraform archive hosts](#terraform)
separately. Escalate provisioning or retrieval failures to security owners rather than creating
replacement credentials.

Trusted Windlass-managed CI jobs must use the designated machine account with read-only access only
to the dedicated Windlass registry project `20977823-c2c1-4665-91c2-b52a011ab6be`, which contains
`STEPSECURITY_REGISTRY_KEY`. Supply that account's bootstrap token through the shared GitHub
Organization secret `BWS_SECURE_REGISTRY_ACCESS_TOKEN`, available only to selected repositories and
trusted workflows. It must not contain a copy of the registry API key and must never be a local
authorized-member token.

Trusted CI retrieves `STEPSECURITY_REGISTRY_KEY` from BWS by secret UUID
`28981c45-874a-4b35-8e59-b525013ace66` at runtime and uses the `gha:` run identifier in
[Workflow Hardening](./workflow-hardening.md#secure-registry-in-github-actions), never a developer's
configuration or Device ID. Do not duplicate the registry key in GitHub secrets or variables.
Untrusted jobs receive neither credential.

### Local Client Integration

Start with
[Dev Machine Guard: Package Config Policies](./dev-machine-guard.md#package-config-policies). Dev
Machine Guard manages npm/Bun/pnpm, pip/uv and Go, including literal device-suffixed credentials in
their approved per-user files. Manual clients follow
[Activate the Low-Risk Secure Registry Key](./secrets-management.md#activate-the-low-risk-secure-registry-key).
BWS stores only the canonical unsuffixed `STEPSECURITY_REGISTRY_KEY`; Dev Machine Guard, native
client configuration and fnox derivations share the machine-wide `STEPSEC_DEVICE_ID`.

Manual clients use native per-user interpolation where supported and `default` references in the
committed project `fnox.toml` for the remaining clients. Follow the canonical
[client configuration and credential matrix](./dev-machine-guard.md#client-configuration) for each
client's exact setup. Manual native files must not persist raw or resolved keys. Only the managed
[approved credential fields](./dev-machine-guard.md#approved-credential-files) may store the literal
Secure Registry key. See the
[Secure Registry key risk assessment](./secrets-management.md#secure-registry-assessment) for its
public-package read-only scope and Low classification.

Package-manager routing remains in per-user device-global files, never project configuration, so
external contributors retain public defaults. The project `fnox.toml` is committed by default and
contains references and nonsecret templates only.

StepSecurity can accept requests without source attribution. Windlass requires
`<key>::dev:<device-id>` for direct local clients. Use the exact resolved Device ID of the approved
[Developer Machine](https://docs.stepsecurity.io/developer-machines/devices), including the
machine-wide `STEPSEC_DEVICE_ID` override. Do not infer it from a hardware serial. The suffix
identifies a reported source; it does not enroll or authenticate the device, prove possession, or
replace API-key authentication.

### Ecosystem-Specific Routing Requirements

For cross-ecosystem GitHub Actions integration, configuration examples, and Harden Runner
requirements, see
[Workflow Hardening: Secure Registry in GitHub Actions](./workflow-hardening.md#secure-registry-in-github-actions).

#### npm

Keep Tarball URL Rewriting enabled in the organization registry settings. Without it, absolute
tarball URLs in npm metadata can send the actual download directly to the public npm registry,
bypassing Secure Registry and its Policy Evaluations. Verify download entries, not just metadata
requests.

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

Repository maintainers must verify each integration at onboarding, after routing, policy,
client-version, OS, credential, or device identity changes, and whenever an audit reveals a
mismatch. These are not per-command checks. Record the client, version, route, and results without
recording credentials.

1. For a local client, record the applicable fixed endpoint from
   [Dev Machine Guard and Package Manager Configuration](./dev-machine-guard.md#secure-registry-endpoints),
   then review the authenticated in-app Secure Registry Setup Guide and record the required
   `windlasstech` username, credential placement, and encoding requirements used. The public guide,
   agent instructions, and standard client documentation do not by themselves verify local
   credential placement.
2. Test the native client with an invalid synthetic key and synthetic Device ID in an isolated test
   profile before live use. Check effective paths, ownership and `0600` permissions or user-only
   ACLs without printing secrets.
   - **Managed clients:** Confirm that only the designated Dev Machine Guard-approved per-user
     credential fields persist synthetic or real literal device-suffixed credentials and that no
     second credential source exists.
   - **Manual clients:** Confirm that per-user native files retain only routing, the nonsecret
     `windlasstech` username values and documented environment references. Verify native
     interpolation where supported and for the remaining clients, verify that the committed project
     `fnox.toml` derives the expected environment values. Run
     `fnox --if-missing error exec --only CARGO_REGISTRIES_STEPSECURITY_TOKEN,TF_TOKEN_registry_terraform_io,BUNDLE_REGISTRY__STEPSECURITY__IO,COMPOSER_AUTH -- true`
     to validate all derived values without printing them. No raw canonical or resolved composed
     credential may persist in a native file.
   - **Every local client:** Reject every other credential copy, including raw or encoded values in
     repository files, lockfiles, URLs, scripts, shell profiles, history, logs, backups, artifacts
     and caches. Repeat the applicable checks after live use. CI must not retain retrieved
     credentials.
3. For local clients, match the managed configured suffix, native interpolated suffix or
   fnox-derived suffix to the approved machine's resolved `device_id`. For trusted CI, check BWS
   retrieval and the expected `gha:` identifier instead.
4. Resolve fresh metadata and download an uncached package through the live integration. Verify
   [direct Terraform archives](#terraform) separately.
5. Open
   [Policy Evaluations](https://docs.stepsecurity.io/packages/secure-registry/policy-evaluations)
   and filter by the expected ecosystem, package, and source. For an authorized-member machine,
   follow the source to the exact **Developer Machine** whose recorded Device ID matches the
   approved device. Confirm that every expected local request has exactly `dev:<device-id>` for that
   device; a missing identifier, a different device, or a raw-key-only request fails verification.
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
   integration verification. Correct the configuration and repeat the checks. Neither a configured
   registry URL nor installation success proves enforcement.

Policy Evaluations provide registry-request evidence. They do not replace lockfile review,
Dependency Review, OSV Scanner, release provenance, SBOM attestations, or artifact verification.

## Dependency Review

The [Dependency Review Action](https://github.com/actions/dependency-review-action) scans pull
requests for vulnerable or non-compliant dependencies before they enter the codebase. It performs
diff-based analysis comparing dependencies in the PR head against the base, identifying changes that
introduce known vulnerabilities or license violations.

> [!NOTE]
>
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

### Why Windlass Maintains OSV Scanner Reusable Workflows

Upstream already provides full-scan and PR reusable workflows, each callable through one
`jobs.<id>.uses:` job. One-line caller convenience alone is therefore not the differentiator.
Windlass maintains local workflow adaptations so security owners can review changes centrally,
propagate reviewed updates to consumers, and apply consistent runner and egress policy.
[PR #19](https://github.com/windlasstech/.github/pull/19) records the original central-management
and security rationale, and [PR #100](https://github.com/windlasstech/.github/pull/100) added
configurable egress.

Harden Runner is the decisive structural constraint. A caller job using `jobs.<id>.uses:` cannot
also define `steps:`, and Harden Runner in another job cannot monitor the called job's separate
runner. Harden Runner must therefore execute inside the reusable workflow as the first step of each
scan job. See
[Harden Runner in Reusable Workflows](./workflow-hardening.md#harden-runner-in-reusable-workflows).
Direct calls to the upstream baseline would not provide this Windlass-controlled step. Central
propagation follows the existing
[internal reusable-workflow trust policy](./workflow-hardening.md#internal-reusable-workflows),
including its `@main` risk acceptance and SHA-pinning rules.

Windlass does not fork scanner or reporter behavior. The local workflows continue to invoke the
upstream OSV Scanner and OSV Reporter actions; the local patch set covers workflow integration,
security hardening, and compatibility.

### Upstream Synchronization Baseline

Both local workflows track OSV Scanner v2.8.1 at commit `b063649de1d90608953d3544d68935524358a428`.
Use these immutable sources when comparing behavior:

- [Upstream full-scan reusable workflow](https://github.com/google/osv-scanner-action/blob/b063649de1d90608953d3544d68935524358a428/.github/workflows/osv-scanner-reusable.yml)
- [Upstream PR reusable workflow](https://github.com/google/osv-scanner-action/blob/b063649de1d90608953d3544d68935524358a428/.github/workflows/osv-scanner-reusable-pr.yml)

For every future baseline update, compare both upstream sources, adopt their other functional
changes, and reapply the complete Windlass patch set below. Update the baseline commit and source
links in the same change, and re-review the difference table instead of replacing the local files
with unmodified upstream copies.

### Intentional Differences from Upstream

| Area                             | Windlass implementation                                                                                                                                                                                             | Reason                                                                                                                                             |
| :------------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | :------------------------------------------------------------------------------------------------------------------------------------------------- |
| Harden Runner                    | `step-security/harden-runner` is the first step in both reusable scan jobs.                                                                                                                                         | Provides required monitoring inside the called job's runner.                                                                                       |
| Egress controls                  | Both workflows add `egress-policy` (default `audit`) and `allowed-endpoints` (default empty, effective with `block`).                                                                                               | Retains the audit floor while allowing caller-configured block mode.                                                                               |
| Workflow names                   | Local workflow display names `OSV Scanner Repository Scan` and `OSV Scanner PR Diff Scan`; internal job IDs and output mappings now match upstream as `osv-scan`.                                                   | Keeps selected local display names while aligning internal job IDs and output mappings with upstream.                                              |
| Permissions                      | Adds explicit workflow-level `permissions: contents: read`; job scopes remain `actions: read`, `contents: read`, and `security-events: write`.                                                                      | Makes the workflow default explicit while retaining the same least-privilege job scopes.                                                           |
| Action reference management      | Local third-party actions use repository-reviewed full-length SHA pins managed by normal dependency automation. Local pins need not textually match upstream when scanner behavior and update policy are preserved. | Synchronization must not downgrade reviewed actions solely for textual parity.                                                                     |
| License and modification notices | Google Apache-2.0 headers are retained and Windlass modification notices are added.                                                                                                                                 | Preserves attribution and identifies local changes.                                                                                                |
| Shell form                       | Result exports use grouped output redirects, PR checkout commands quote `BASE_REVISION` and `GITHUB_SHA`, and `printf` writes an explicit newline before each `GITHUB_OUTPUT` delimiter.                            | Combines ShellCheck compliance with reliable delimiter termination when JSON has no trailing newline; no byte-for-byte output identity is claimed. |
| Merge-group compatibility        | Normal PRs use `github.base_ref` for base checkout; `merge_group` uses `github.event.merge_group.base_sha`. The PR-specific Code Scanning URL prints only for `pull_request`.                                       | The existing local caller routes `merge_group` to the PR reusable workflow, while `GITHUB_BASE_REF` is PR-only.                                    |
| Matrix artifact naming           | PR SARIF artifacts use the `matrix-property` prefix, matching Full SARIF and PR JSON artifacts.                                                                                                                     | Prevents artifact-name collisions between matrix jobs in the same run.                                                                             |
| Failure-tolerant result exports  | When `export-results` is enabled, both workflows run the export step unless cancelled, including after a vulnerability verdict, so requested existing JSON remains available.                                       | Intentionally differs from upstream implicit-success behavior.                                                                                     |

All other functional behavior tracks the baseline, including the remaining inputs and outputs,
`runs-on`, `matrix-property` prefixes, conditional guards, JSON exports, artifact behavior,
`!cancelled()` upload guards, code-scanning URLs, and error troubleshooters, except for the
intentional differences documented above.

### Recommended Defaults

- `upload-sarif: true`: upload results to the repository's code scanning dashboard
- `fail-on-vuln: true`: fail the workflow when vulnerabilities are found
- `scan-args` defaulting to `-r` plus `./` for automatic recursive lockfile detection

Repository-specific overrides are supported:

- Set `upload-sarif: false` when SARIF upload should not be used for that repository
- Override `scan-args` for explicit lockfiles, generated dependency artifacts, or excluded paths
- Use `fail-on-vuln: false` only for short initial calibration, then restore the standard default of
  `true`

### Consumer Caller Example

```yaml
name: OSV Scanner PR Diff Scan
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
[`osv-scanner.yml`](../../.github/workflows/osv-scanner.yml) workflow. Consult it as a working
reference consumer when wiring the PR diff scan and full scan into your own repository.

### Security-Relevant Consumer Compatibility

- **Artifact retention and data exposure:** The full workflow uploads a SARIF artifact. The PR
  workflow uploads SARIF plus raw old-results and new-results JSON artifacts. Each artifact has
  five-day retention. These are additional copies of dependency and vulnerability data, so include
  artifact access and retention in the repository's data-exposure review.
- **Independent artifact and output controls:** Artifact uploads use `!cancelled()` guards and are
  independent of `upload-sarif` and `export-results`. Setting `upload-sarif: false` disables only
  the code-scanning upload, while `export-results` controls only JSON job outputs. Neither input
  disables artifact uploads.
- **Block-mode artifact endpoints:** Artifact uploads add network traffic beyond scanning and SARIF
  upload. Before enabling block mode, consumers must establish artifact, results-service, and
  object-storage destinations from actual Harden Runner audit telemetry for their own environment,
  then derive `allowed-endpoints` from those observations. Do not guess endpoints or copy
  environment-specific endpoint lists from another repository.
- **Custom and self-hosted runners:** The `runs-on` input accepts custom and self-hosted runner
  labels. Selected runners must be trusted for the caller repository and its scan data, and must be
  compatible with the Docker-based actions and Harden Runner. The workflow does not validate either
  property.
- **Failed scans:** The workflows fail closed when a failed scan leaves required JSON output missing
  or empty. A failed full scan cannot be reported as no vulnerabilities, and a failed PR scan cannot
  be reported as no new vulnerabilities, merely because the result file is absent or empty.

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
- [Tassio et al., _Hurry Up and Wait: Malware Detection Timelines and Minimum Release Age for npm_](https://doi.org/10.1145/3848003.3848013)
  ([author-hosted PDF](https://ldklab.github.io/assets/papers/scored26-relage.pdf))
- [PyRank: How long do packages flagged as malicious stay on PyPI?](https://pyrank.org/advisories/time-on-pypi/)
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
