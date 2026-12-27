# Dev Machine Guard and Package Manager Configuration

> [!NOTE]
>
> This page is part of the Windlass organization security policy. Start with
> [SECURITY.md](../../SECURITY.md).

## Audience and Access Model

This page applies the
[organization-wide audience and access model](../../SECURITY.md#audience-and-access-model) to local
Secure Registry and package-manager configuration:

- **External contributors** use their normal public registries without Windlass credentials or
  StepSecurity dashboard access. Do not select Secure Registry in project configuration or redirect
  a user configuration path into a repository. Public contribution access grants no protected
  registry or organization access.
- **Authorized Windlass members** with local-secret access use Dev Machine Guard on approved devices
  for the managed npm, Bun, pnpm, pip, uv and Go clients. The manual Cargo, Terraform, Maven,
  Gradle, NuGet, Bundler and Composer clients use native per-user configuration with BWS and fnox
  shell integration for runtime credentials. Membership alone does not grant access.
- **Repository maintainers** review package-manager clients, repository routing, manifests and
  lockfiles, and verify Secure Registry Policy Evaluations. These responsibilities do not transfer
  central policy or key ownership.
- **Windlass security owners** own central Secure Registry policy in the StepSecurity dashboard and
  the shared registry-key lifecycle, including issuance, rotation and access decisions.
- **Trusted Windlass-managed CI jobs** retrieve the registry key from BWS at runtime through
  [Workflow Hardening](./workflow-hardening.md#secure-registry-in-github-actions), not through the
  local setup below. They never receive a member's local bootstrap token. Untrusted pull-request
  jobs receive no registry credential.

Before provisioning credentials, confirm that the device is enrolled in the Windlass organization
and the approved agent is running. Windlass trusts the agent and the security owners who assign
policies to change per-user routing and credentials. Stop credentialed use if you cannot establish
that trust.

## Package Config Policies

Windlass security owners assign native Package Config Policies for the applicable clients. Check the
effective configuration against the [Secure Registry endpoints](#secure-registry-endpoints).

| Policy     | Clients                                       | Managed per-user files                                           |
| :--------- | :-------------------------------------------- | :--------------------------------------------------------------- |
| npm family | [npm, Bun and pnpm](#javascript-npm-bun-pnpm) | `~/.npmrc`                                                       |
| PyPI       | pip and [uv](#configure-uv)                   | `~/.netrc` for credentials, `pip.conf` and `uv.toml` for routing |
| Go         | [Go](#configure-go)                           | `~/.netrc` for credentials, `go/env` for routing                 |

The agent restores managed settings when they drift. Change the assigned policy rather than relying
on local edits. Drift restoration does not rotate API keys or guarantee that requests reach the
registry. Verify actual resolution and download requests in
[Policy Evaluations](./dependency-security.md#verification-and-audit).

> [!IMPORTANT]
>
> Dev Machine Guard Package Config Policies do **not** cover the manual clients:
> [Cargo](#configure-cargo), [Terraform](#configure-terraform), [Maven](#configure-maven),
> [Gradle](#configure-gradle), [NuGet](#configure-nuget), [Bundler](#configure-bundler) or
> [Composer](#configure-composer). For these clients,
> [activate the Low-risk Secure Registry key](./secrets-management.md#activate-the-low-risk-secure-registry-key)
> and use the native configuration plus one of the runtime credential paths below. Do not store raw
> or resolved keys in their native files.

## Device Identity

The local credential has the form `<key>::dev:<device-id>`. Set `STEPSEC_DEVICE_ID` once as a
machine-wide environment variable during approved device setup. The
[official installation script documentation](https://docs.stepsecurity.io/developer-machines/installation/script.md?displayAgentInstructions=false&markdownSource=page-action)
states that this variable overrides `device_id` in `config.json` on every Dev Machine Guard run.
With neither set, the hardware serial is used. No separate `fnox.local.toml` or `config.json` edit
is needed when the machine-wide variable is already correct.

Native client configuration and fnox-derived credentials read the same `STEPSEC_DEVICE_ID` value.
The Device ID is nonsecret, client-supplied attribution. It neither authenticates the device nor
binds the key to it.

Compare the suffix with the exact Device ID recorded for the approved device in Dev Machine Guard.
Confirm that Policy Evaluations attributes the requests to that developer machine. Check during
onboarding, after changes to device identity, credentials, policy or routing, and whenever audit
records disagree with the expected source. Do not query the Device ID before every command. Stop
credentialed use until any missing or mismatched ID or attribution is resolved.

## Credential File Lifecycle

Windlass accepts **literal, device-suffixed credentials** only in Dev Machine Guard-managed
`~/.npmrc` and `~/.netrc` (`_netrc` on Windows), and only for the Secure Registry key. See the
[Secure Registry key risk assessment](./secrets-management.md#secure-registry-assessment) for its
public-package read-only scope, Low classification and accepted residual exposure. Manual clients
must
[activate the Low-risk Secure Registry key](./secrets-management.md#activate-the-low-risk-secure-registry-key)
instead of storing it. Their per-user native files may contain routing, environment-variable
references and the nonsecret `windlasstech` username, but never raw or resolved Secure Registry
keys.

For Dev Machine Guard-managed files, inspect permissions after provisioning and every replacement:
the agent must preserve `0600`, an equivalent user-only ACL or stronger access without requiring
manual edits. Do not chmod a managed file if the agent will rewrite it; report the policy or
platform failure and stop credentialed use if user-only access cannot be maintained. Keep
credentials out of repositories, synced dotfiles, shell history, logs and diagnostic output.

Treat managed credential files as plaintext. Any process running as the user can read them, even in
a fresh shell. Activated shells and their children can also read injected registry values. Skip
lifecycle scripts where supported. Run necessary reviewed scripts separately in an environment
without access to the credentials or the files that contain them.

### Approved credential files

Only these Dev Machine Guard-managed native per-user locations may hold a resolved Secure Registry
credential. Routing-only and manual-client files must not contain one.

| Client         | Approved credential location                                                |
| :------------- | :-------------------------------------------------------------------------- |
| npm, Bun, pnpm | `~/.npmrc`: registry-scoped `_authToken`                                    |
| pip, uv, Go    | `~/.netrc` or Windows `_netrc`: `machine registry.stepsecurity.io` password |

`uv.toml`, `pip.conf` and `go/env` remain routing-only and must not contain the credential.
Manual-client files may contain routing, environment-variable references and nonsecret attribution,
but never a raw or resolved key. All other credential files, aliases and stores are unapproved
unless separately classified and approved under the risk model.

When detaching a policy or offboarding a device, stop use, remove the assignment and verify that
managed routing and credentials are gone. Remove residual entries manually, preserving unrelated
settings in shared files such as `~/.netrc`. During migration and offboarding, remove legacy literal
Secure Registry values from manual-client files. For manual BWS delivery, also revoke obsolete
bootstrap access, project grants and local keychain entries under
[Token Lifecycle and CLI State](./secrets-management.md#token-lifecycle-and-cli-state). Detaching
cannot erase copied values or revoke the shared key. If the device is unavailable or access must end
for a former holder, [revoke and replace the key](#rotation-and-revocation).

## Secure Registry Endpoints

Secure Registry endpoints are fixed; they do not vary by device or account. Use these values from
the [Secure Registry Setup Guide](https://docs.stepsecurity.io/packages/secure-registry/setup-guide)
without substituting a tenant- or device-specific hostname:

| Ecosystem                   | Fixed endpoint                                             |
| :-------------------------- | :--------------------------------------------------------- |
| JavaScript (npm, Bun, pnpm) | `https://registry.stepsecurity.io/javascript`              |
| PyPI                        | `https://registry.stepsecurity.io/python`                  |
| Maven                       | `https://registry.stepsecurity.io/java`                    |
| NuGet/.NET                  | `https://registry.stepsecurity.io/dotnet`                  |
| Go                          | `https://registry.stepsecurity.io/go`                      |
| RubyGems                    | `https://registry.stepsecurity.io/ruby`                    |
| Cargo                       | `https://registry.stepsecurity.io/rust`                    |
| Packagist (PHP)             | `https://registry.stepsecurity.io/php`                     |
| Terraform providers         | `https://registry.stepsecurity.io/terraform/v1/providers/` |
| Terraform modules           | `https://registry.stepsecurity.io/terraform/v1/modules/`   |

## Client Configuration

Only the Low Secure Registry key may persist as a literal, and only in the managed
[approved credential files](#approved-credential-files). Managed clients must not add a second
credential source. Manual clients use BWS and fnox through one of two paths:

- **Native interpolation:** Maven, Gradle and NuGet read `STEPSECURITY_REGISTRY_KEY` and
  `STEPSEC_DEVICE_ID` directly and compose `<key>::dev:<device-id>` in their per-user native
  configuration. This is the preferred path where supported.
- **fnox-derived credentials:** Cargo, Terraform, Bundler and Composer use `default` references in
  the reviewed, committed project `fnox.toml`. fnox automatically composes the native environment
  values from the canonical BWS key and the same machine-wide `STEPSEC_DEVICE_ID`.

All package-manager configuration files below are **per-user device-global files**, never project
configuration. This preserves public registry defaults for external contributors. Conversely, the
project `fnox.toml` is committed and versioned by default so directory entry can activate shell
integration. It contains secret references and nonsecret templates only, not literal credentials.

Examples show placeholders, not credentials. The nonsecret username is `windlasstech`. Do not add a
scheme prefix or URL-encode the token.

**For managed clients, the examples are verification targets, not instructions to maintain a second
configuration.** Change the assigned policy rather than copying examples into managed files. For
manual clients,
[activate the Low-risk Secure Registry key](./secrets-management.md#activate-the-low-risk-secure-registry-key),
then use the documented native files and fnox-derived environment values without inline assignments
or credential-generation wrappers. Follow
[Dependency Security: Verification and Audit](./dependency-security.md#verification-and-audit) for
lockfile, script, metadata and download checks.

### JavaScript (npm, Bun, pnpm)

> [!NOTE]
>
> The Dev Machine Guard npm policy manages `~/.npmrc` for npm, Bun and pnpm. Without printing the
> token, verify that the effective file has `registry=https://registry.stepsecurity.io/javascript`
> and a `//registry.stepsecurity.io/javascript/:_authToken` entry containing the approved
> device-suffixed credential. This is the policy verification target, not a hand-maintained recipe.

Keep **Tarball URL Rewriting** enabled. This exact registry-and-scope pair comes from the Setup
Guide: the registry URL intentionally has no trailing slash, while `/javascript/` is the required
auth path prefix. Do not shorten it or replace it with a host-only scope. Rewriting affects only
requests that use Secure Registry; external contributors using normal public registries do not pass
through it and are not forced to authenticate. Check for conflicting project settings and absolute
tarball URLs, then verify both metadata and actual tarball requests in Policy Evaluations; the
rewriting setting alone is not proof. Do not duplicate the token in `bunfig.toml` or send it to a
scanner service.

Install commands do not replace the configured install-time release-age gate. This repository's
`bunfig.toml` enforces `minimumReleaseAge = 604800` (seven days) for Bun. Other package managers
need their reviewed ecosystem-specific release-age controls; do not infer a gate from command flags
alone. Lockfile requirements, Dependabot cooldowns, and Secure Registry server-side cooldowns remain
independent controls.

#### Configure npm and Bun

Use these commands only in a project that commits the corresponding lockfile. This repository
commits `bun.lock`, so its applicable example is the Bun command, not `npm ci`.

```sh
# package-lock.json
npm ci --ignore-scripts --no-audit --no-fund
# bun.lock
bun install --frozen-lockfile --ignore-scripts
```

`--no-audit` skips npm's separate audit protocol; it does not disable Dependency Review, OSV
Scanner, or other repository checks. Run those controls separately and do not treat an npm audit
operation as a substitute. Use a separately reviewed integration for any npm audit request rather
than broadening the routine install path.

#### Configure pnpm

Use a stable patched release (`>=10.34.2 <11.0.0` or `>=11.5.3`), not a prerelease. Confirm the
client uses the managed `~/.npmrc`. Do not duplicate credentials in `auth.ini` or point
`NPM_CONFIG_USERCONFIG` or `PNPM_CONFIG_NPMRC_AUTH_FILE` at repository files. With `pnpm-lock.yaml`,
run `pnpm install --frozen-lockfile --ignore-scripts`.

### Configure the shared netrc entry

> [!NOTE]
>
> The Dev Machine Guard PyPI and Go policies manage `~/.netrc` (`_netrc` on Windows). Verify one
> host entry using the tenant from the authenticated Setup Guide and the approved device-suffixed
> credential:
>
> ```text
> machine registry.stepsecurity.io login <tenant> password <key>::dev:<device-id>
> ```
>
> `.netrc` matches the host rather than the full endpoint path. This single entry therefore applies
> to `/python` for pip and uv and to `/go` for Go. Do not create path-specific duplicate entries,
> URL credentials or a second credential store.

### Configure uv

> [!NOTE]
>
> Pip and uv use the [shared host entry](#configure-the-shared-netrc-entry) for authentication. The
> Dev Machine Guard PyPI policy manages the per-user `uv.toml` and `pip.conf` in addition to the
> shared host entry. Do not add a public fallback index.

Check the default index in `uv.toml`:

```toml
[[index]]
name = "stepsecurity"
url = "https://registry.stepsecurity.io/python"
default = true
authenticate = "always"
```

For pip, verify that the managed user-level `pip.conf` selects the same PyPI endpoint:

```ini
[global]
index-url = https://registry.stepsecurity.io/python
```

For uv, run `uv sync --locked` with the committed `uv.lock`. Use `--no-build` only when the project
intentionally disables source builds; it is not a sandbox.

### Configure Go

> [!NOTE]
>
> The Dev Machine Guard Go policy manages `GOPROXY` in the user's `go/env` and the
> [shared host entry](#configure-the-shared-netrc-entry) in `~/.netrc`. Require Go `1.24` or later
> for the documented `GOAUTH` behavior; older versions require a separately reviewed integration.
> Use native `GOAUTH=netrc`, which is Go's default authentication mode; `go env GOAUTH` must return
> `netrc`, not `off` or an unexpected helper. The effective settings must be:
>
> ```text
> GOPROXY=https://registry.stepsecurity.io/go
> GOAUTH=netrc
> ```
>
> Do not append module paths, another proxy, or a `direct` fallback. Leave `GOSUMDB` at its default.

Follow [Go checksum routing](./dependency-security.md#go) for `sum.golang.org` reachability. Review
private-module exceptions; do not add `GOPRIVATE`, `GONOPROXY`, or `GONOSUMDB` for public modules.
Start with reviewed `go.mod` and `go.sum`. Run `go mod tidy -diff` and require no differences; it
reports required changes without writing either file. Then run `go mod download` and finish with
`git diff --exit-code -- go.mod go.sum`. This detects rather than prevents changes: if it fails,
stop and review or restore the modified files through the normal reviewed recovery process before
retrying. Do not use a mutating `go mod tidy` invocation to make a routine download pass.

### Configure Cargo

Dev Machine Guard does **not** manage Cargo. Configure crates.io source replacement and the built-in
token provider in `$CARGO_HOME/config.toml`, which defaults to `~/.cargo/config.toml`:

```toml
[registries.stepsecurity]
index = "sparse+https://registry.stepsecurity.io/rust/"
credential-provider = "cargo:token"

[source.crates-io]
replace-with = "stepsecurity"
```

Do not run `cargo login` or store a static token in `$CARGO_HOME/credentials.toml`. The committed
project `fnox.toml` derives `CARGO_REGISTRIES_STEPSECURITY_TOKEN` from the canonical BWS key and
`STEPSEC_DEVICE_ID`; the native `cargo:token` provider reads that environment value. Run
`cargo fetch --locked` with `Cargo.lock`. Review Git dependencies separately; crates.io source
replacement does not cover them.

### Configure Terraform

Dev Machine Guard does **not** manage Terraform. Secure Registry support is **Beta** for Terraform
CLI with `registry.terraform.io`. Require Terraform `1.2` or later for `TF_TOKEN_*` environment
variables. Keep normal project source addresses. Put only the service routes in `~/.terraformrc` or
`%APPDATA%\terraform.rc` on Windows:

```hcl
host "registry.terraform.io" {
  services = {
    "providers.v1" = "https://registry.stepsecurity.io/terraform/v1/providers/"
    "modules.v1"   = "https://registry.stepsecurity.io/terraform/v1/modules/"
  }
}
```

Do not add a `credentials` block. Terraform selects credentials by the original source hostname
before applying the services redirect. The committed project `fnox.toml` derives
`TF_TOKEN_registry_terraform_io` from the canonical BWS key and `STEPSEC_DEVICE_ID`; do not use a
`registry.stepsecurity.io` credential instead, because that would not authenticate these provider
and module source requests.

Run `terraform init -lockfile=readonly` for routine initialization so it fails rather than changing
`.terraform.lock.hcl`. For intentional provider changes, use a separately reviewed command and
inspect the lockfile diff before committing it. Review and commit `.terraform.lock.hcl` for provider
versions and checksums. Allow approved provider and module archive hosts separately and verify
direct downloads independently of [registry requests](./dependency-security.md#terraform).

### Configure Maven

In `~/.m2/settings.xml`, mirror Maven Central to the Java endpoint. The `<server>` ID must match the
mirror ID (or repository ID for a direct repository), and the official Secure Registry username is
`windlasstech`. Maven resolves both environment references from the activated shell, so the file
contains no raw or resolved key.

```xml
<settings>
  <mirrors>
    <mirror>
      <id>stepsecurity</id>
      <mirrorOf>central</mirrorOf>
      <url>https://registry.stepsecurity.io/java</url>
    </mirror>
  </mirrors>
  <servers>
    <server>
      <id>stepsecurity</id>
      <username>windlasstech</username>
      <password>${env.STEPSECURITY_REGISTRY_KEY}::dev:${env.STEPSEC_DEVICE_ID}</password>
    </server>
  </servers>
</settings>
```

### Configure Gradle

Do not store `secureRegistryPassword`, the raw canonical key or a resolved composed credential in
`$GRADLE_USER_HOME/gradle.properties`. Use the reviewed per-user `$GRADLE_USER_HOME/init.gradle`
(default `~/.gradle/init.gradle`), not project `app/build.gradle`, so external contributors retain
their public repositories. The official username is `windlasstech`. `Provider.zip` composes the
credential from the canonical BWS key and machine-wide Device ID without storing either value in the
script:

```groovy
allprojects {
    def secureRegistryPassword = providers.environmentVariable("STEPSECURITY_REGISTRY_KEY")
        .zip(providers.environmentVariable("STEPSEC_DEVICE_ID")) { key, deviceId ->
            "${key}::dev:${deviceId}"
        }

    repositories {
        maven {
            url = uri("https://registry.stepsecurity.io/java")
            credentials {
                username = "windlasstech"
                password = secureRegistryPassword.orNull
            }
        }
        mavenCentral()
    }
}
```

Keep Secure Registry above `mavenCentral()` as shown. Provider API avoids eager `System.getenv`
capture, but does not guarantee that resolved repository credentials stay out of the configuration
cache. Use a reviewed cache-safe configuration and disable the cache if resolved values would be
captured. Gradle can expose environment and authentication values to build logic, so run only
trusted builds under the accepted Low-risk plaintext boundary. Alternatively, use an approved
artifact repository manager with Secure Registry upstream. Do not put the protected registry or
credentials in project build or settings files.

### Configure NuGet

In the user-level `NuGet.Config`, add the .NET endpoint under `packageSources` with the name
`stepsecurity`. Disable competing public routes for covered packages. Under
`packageSourceCredentials`, use a matching `stepsecurity` element with `Username` set to
`stepsecurity` and `ClearTextPassword` set to
`%STEPSECURITY_REGISTRY_KEY%::dev:%STEPSEC_DEVICE_ID%`. NuGet supports `%NAME%` environment
references cross-platform, so the file retains references rather than a raw or resolved secret. Run
NuGet from an activated shell and never save the expanded value.

### Configure Bundler

In `~/.bundle/config`, set only the mirror for `https://rubygems.org` to
`https://registry.stepsecurity.io/ruby`. The committed project `fnox.toml` derives
`BUNDLE_REGISTRY__STEPSECURITY__IO` as `<tenant>:<key>::dev:<device-id>` from the canonical BWS key,
the nonsecret `windlasstech` username and `STEPSEC_DEVICE_ID`. Keep the public source in `Gemfile`
and run `bundle install` without an inline assignment. Do not store credentials in project
`.bundle/config` or use `GEM_HOST_API_KEY` for dependency reads. Project-local configuration takes
precedence over the environment and global configuration, so reject conflicting project-local
settings before use.

### Configure Composer

Configure `$COMPOSER_HOME/config.json` with the Secure Registry repository and disable the default
Packagist route:

```json
{
  "repositories": [
    {
      "type": "composer",
      "url": "https://registry.stepsecurity.io/php"
    },
    {
      "packagist.org": false
    }
  ]
}
```

Do not store a raw or resolved key in `$COMPOSER_HOME/auth.json`, project `composer.json`, project
`auth.json` or any other file. The committed project `fnox.toml` derives the complete
`COMPOSER_AUTH` JSON from the canonical BWS key, the nonsecret `windlasstech` username and
`STEPSEC_DEVICE_ID`. Composer reads that environment value directly, so run `composer install`
without a credential-generation wrapper or inline assignment.

Keep **Dist URL Rewriting** enabled. Follow the
[Packagist lockfile migration](./dependency-security.md#packagist-php) for existing download URLs.
Review changes for credential exposure and confirm external contributors can still install without
Windlass credentials.

## Rotation and Revocation

Windlass security owners coordinate planned rotation across local devices and trusted CI:

1. Identify the active Secure Registry key (Primary or Secondary). Prepare a fresh replacement in
   the other slot after checking that no consumer still depends on it.
2. In the StepSecurity dashboard, edit the credential value in each affected Package Config Policy,
   save it and apply the updated policy to the original device set. Let the agent distribute that
   policy, then verify the effective `~/.npmrc` and `~/.netrc` values and device attribution on
   every online device. If a device does not receive the replacement, stop its credentialed use and
   correct the policy rather than creating a second credential store. Issuing a new key does not
   itself update any policy or managed file.
3. Update the canonical **unsuffixed** `STEPSECURITY_REGISTRY_KEY` once in Bitwarden Secrets Manager
   (BWS) for both manual clients and
   [trusted CI](./secrets-management.md#ci-and-service-boundaries). Refresh manual-client
   environments with the documented
   [activation and rotation procedure](./secrets-management.md#activate-the-low-risk-secure-registry-key),
   including `fnox daemon clear` when the daemon is enabled and refresh of any sync cache. Restart
   clients holding the old value and CI jobs holding the old key.
4. Verify local and CI requests in
   [Policy Evaluations](./dependency-security.md#verification-and-audit). Revoke the old key in
   Secure Registry and confirm it no longer works. Keep offline devices out of service until their
   credentials and attribution have been checked.

For suspected exposure, stop affected use and notify security owners immediately. Revoke the exposed
key at the issuer without waiting for rollout, replace it for remaining authorized consumers and
review Policy Evaluations for misuse. Changing BWS alone invalidates neither managed file copies nor
values already delivered to activated processes.
