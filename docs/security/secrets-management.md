# Secrets Management

> [!NOTE]  
> This page is part of the Windlass organization security policy. Start with
> [SECURITY.md](../../SECURITY.md).

## Audience and Access Model

- **Everyone, including external contributors:** Follow the repository contribution and security
  policies. External contributors use the
  [external contributor path](../../CONTRIBUTING.md#external-contributor-path), receive no BWS
  access token or other bootstrap token and no Organization secrets, and do not need fnox to
  contribute. A contribution workflow is not a promise of credential-free builds, including
  production builds. Builds that require protected credentials remain restricted to authorized
  members or trusted Windlass-managed CI jobs.
- **Authorized Windlass members:** Only explicitly provisioned members with approved local-secret
  access are authorized members for this policy. They may use BWS and fnox on approved devices,
  within their granted project scope.
- **Repository maintainers:** Maintainers review repository changes and coordinate access requests.
  Windlass membership or repository maintainership alone does not grant every credential or any BWS
  project access.
- **Windlass security owners:** Security owners own this policy and secret-access approvals.
  Explicitly authorized secret administrators may perform delegated secret administration.
- **Trusted Windlass-managed CI jobs:** These jobs receive only task-required credentials through
  the CI boundaries below. They never inherit an authorized member's local bootstrap token.

The broader [SECURITY access model](../../SECURITY.md#audience-and-access-model) applies alongside
these role boundaries.

Only authorized Windlass members with approved local-secret access use BWS and fnox for local
development on approved devices. Windlass uses BWS for selected secrets shared between those devices
and trusted Windlass-managed CI jobs. For local development, fnox retrieves BWS values through a
keychain-backed bootstrap credential. The preferred registry-command path is the fnox credential
proxy with its OS sandbox, with process-scoped `fnox exec` as the fallback for trusted commands.
This page is the canonical policy for local secret handling and CI secret storage and access
boundaries.

## Scope

This policy covers approved devices used by authorized Windlass members and the trusted commands
that run on them, together with trusted Windlass-managed CI jobs and service storage and access
boundaries. Retrieve downstream secrets, such as package registry tokens, from BWS. Do not activate
secrets in the interactive shell. Local fnox use by an authorized member does not change CI
authentication, storage, or access boundaries.

## CI and Service Boundaries

Secrets needed only in GitHub Actions default to native GitHub encrypted secrets at the appropriate
Organization, repository, or environment scope. Use Organization secrets for approved shared
credentials, repository secrets for repository-specific credentials, and environment secrets when
environment protection rules or approval boundaries are needed. Restrict each Organization secret to
selected repositories that need it, and expose secrets only in jobs that need them. Secrets needed
on both local machines and CI may be managed in BWS and retrieved in CI using the official
`bitwarden/sm-action`. Other CI systems and service clients must use their approved protected secret
facilities.

A shared-BWS workflow must use a dedicated CI machine account with read-only access only to the BWS
projects it requires. Store its access token as a native GitHub encrypted secret named
`BWS_ACCESS_TOKEN` at the narrowest appropriate Organization, repository, or environment scope. This
token is only the integration's BWS bootstrap credential; it is not a copy of a downstream secret.
Never reuse or copy an authorized Windlass member's local bootstrap token into CI. The authorized
member's local token bootstrap and shell handling guidance in
[Bootstrap Authentication](#bootstrap-authentication) and
[Token Lifecycle and CLI State](#token-lifecycle-and-cli-state) is separate and does not authorize
CI token reuse.

Use the pinned official action to retrieve shared BWS secrets in a trusted GitHub Actions job:

```yaml
- name: Retrieve shared secrets from BWS
  uses: bitwarden/sm-action@1238aae8fc64b212641190a9227c8a734ab1a793 # v3.0.1
  with:
    access_token: ${{ secrets.BWS_ACCESS_TOKEN }}
    cloud_region: eu
    secrets: |
      <BWS_SECRET_UUID> > ENV_NAME
    set_env: true
```

Windlass uses the Bitwarden EU cloud at `https://vault.bitwarden.eu`, so every `sm-action`
invocation must explicitly set `cloud_region: eu`. Upstream `sm-action` defaults `cloud_region` to
`us`; do not rely on that default. Do not set `base_url` to the EU cloud vault URL because
`base_url`, `identity_url`, and `api_url` are endpoint overrides for self-hosted installations, not
for EU cloud selection.

The `access_token` and `secrets` inputs are required. Set `access_token` to the dedicated CI machine
account's `BWS_ACCESS_TOKEN`. In `secrets`, each `<BWS_SECRET_UUID> > ENV_NAME` line maps the BWS
secret with that UUID to the named environment variable. The `set_env` input defaults to `true` but
is explicit in this example: retrieved values become masked environment variables for later steps in
the same job. The action also exposes each retrieved value as a step output.

Masking is only log redaction, not a security boundary. Retrieve shared secrets only in trusted
jobs, minimize the later code that runs in those jobs, never print values or write them to logs,
artifacts, repository files, or other persistent locations, and do not expose them to untrusted
pull-request code. If a client requires a temporary credential file on an ephemeral runner, restrict
it to that runner and remove it with an `if: always()` cleanup step.

Where block-mode egress filtering is used, its allow-list must include the Bitwarden service
endpoints required by the pinned action. Determine the required endpoints from the action's official
configuration and audit telemetry; do not assume hostnames.

Using BWS for shared local and CI secrets does not relax CI authentication requirements, routing,
verification, or other workflow controls.

## Local Secret Handling

Do not place literal secret values in `.npmrc`, `.env`, shell profiles, scripts, documentation,
shell history, or command arguments. Do not manually assign downstream secret values to environment
variables. Do not write retrieved values to repository files, even ignored files, or print or log
them. `.env.example` may list required variable names without values, but do not generate real
`.env` files.

Use fnox for local secret retrieval and delivery through its built-in `bitwarden-sm` provider. Do
not create a custom BWS helper or use direnv `.envrc` files for this flow. jq is not required. The
only interactive value entry in the default flow is the hidden fnox prompt for the per-device BWS
bootstrap token described below.

Applications may read the process environment. With `fnox exec`, the selected command receives the
actual downstream token. With the credential proxy, it receives only a generated placeholder and
fnox inserts the real token into an approved outbound request. If an application loads dotenv files,
verify merge order and precedence so a file cannot override injected values or redirect credentials.

## Bootstrap Authentication

### Install fnox and the provider CLI

Each authorized Windlass member with approved local-secret access installs fnox for their own OS
user on each approved machine. This per-user, per-machine installation is the sole supported model.
It is not system-wide, is not installed for all accounts, and is not project-local.

The global `~/.config/mise/config.toml` must contain this fnox configuration:

```toml
[settings]
minimum_release_age = "7d"

[tools]
fnox = { version = "latest", auto_update = true }
```

Install fnox and validate the effective configuration and local installation:

```sh
mise install fnox@latest
mise config explain
mise ls --current
mise doctor
```

`auto_update = true` is honored only for tools in the global mise configuration. The
`tool_update.check_duration` interval determines when a check is due. Due checks run on shim or
`mise exec` launch and at activated-shell prompts; mise tasks do not trigger them. Offline, CI, and
locked operation do not auto-update.

The `7d` minimum release age filters moving `latest` releases. It is an eligibility delay, not a
guarantee that a release will be installed exactly seven days later or a safety verdict. Windlass
requires `7d` rather than the mise default of 24h.

A failed or offline update warns and runs the installed version; background errors are visible in
`mise doctor`. This availability fallback is not authorization for secret-bearing fnox use. If the
installed version is revoked, known-vulnerable, or otherwise disallowed, stop that use until fnox is
updated to an allowed version.

For an emergency security update, a Windlass security owner must explicitly approve this one-command
exception:

```sh
mise upgrade --minimum-release-age 0s fnox
```

Do not turn the exception into a global `0s` setting or a permanent cooldown exclusion. The
persistent configuration remains `latest`, `auto_update = true`, and `7d`.

The official `bws` CLI must be on a trusted `PATH` for the built-in `bitwarden-sm` provider. Verify
both CLIs before enrollment:

```sh
fnox --version
bws --version
```

Keep provider CLIs and any fnox plugins under the same review and update controls as fnox itself.

### Review the committed configuration

Participating repositories commit a reviewed `fnox.toml` at the repository root. Following
[fnox's guidance for using an existing vault](https://fnox.jdx.dev/guide/existing-vault.html), the
file contains provider, project, item, and field references plus non-secret configuration only,
never secret values. Authorized members use their approved per-device credentials and run explicit
fnox commands from the repository root with default configuration discovery. Automatic discovery for
these explicit commands is allowed, but Windlass's prohibition on fnox shell activation for Windlass
secrets remains.

CODEOWNERS and pull-request review are organizational change controls, not a fnox-enforced
content-revision approval gate, runtime approval mechanism, or sandbox. Members must use trusted
reviewed checkouts and review the current working tree plus every loaded layer, import, provider,
plugin, and rule before secret use.

Default discovery merges the global `$FNOX_CONFIG_DIR/config.toml` (default
`~/.config/fnox/config.toml`), parent-directory and current-directory configs, the active
`fnox.<profile>.toml` files, `fnox.local.toml`, and imports. Later and closer layers override
earlier ones; within a directory, local overrides take precedence over profiles and the base config.
The committed file is not the only loaded layer.

From the repository root, inspect the configuration and effective proxy rules:

```sh
fnox config-files
fnox proxy rules
```

The first command shows the loaded set. The second validates effective proxy rules without resolving
secrets.

The repository-root `fnox.toml` is the operational configuration for this repository. The following
is a non-operational starting template for other repositories, not a second canonical copy that must
match this repository's paths or rules. Replace only the documented placeholders through the
approved review flow and commit the reviewed result as `fnox.toml` at that repository's root. The
built-in BWS provider uses the dedicated Windlass registry project below; its project ID is a
non-secret identifier. Use a separate configuration for each narrow registry scope:

```toml
[providers.keychain]
type = "keychain"
service = "com.windlasstech.bws"

[providers.bws]
type = "bitwarden-sm"
project_id = "20977823-c2c1-4665-91c2-b52a011ab6be"

[secrets]
BWS_ACCESS_TOKEN = { provider = "keychain", value = "BWS_ACCESS_TOKEN", if_missing = "error", env = false }
STEPSECURITY_REGISTRY_KEY = { provider = "bws", value = "STEPSECURITY_REGISTRY_KEY", if_missing = "error", env = "exec" }

[proxy]
egress = "strict"
sandbox = true
audit = true
sandbox_allow_read = ["~/.npmrc"]
sandbox_allow_write = ["~/.npm"]

[[proxy.rules]]
secret = "STEPSECURITY_REGISTRY_KEY"
domain = "<APPROVED_REGISTRY_HOST>"
header = "authorization"
methods = ["GET"]
# Deliberately no paths: scoped npm metadata contains encoded slashes.
```

The built-in provider invokes `bws` with the configured project and matches the returned BWS key
name `STEPSECURITY_REGISTRY_KEY`; the provider `value` is a key name, not a secret UUID. It reads
`FNOX_BWS_ACCESS_TOKEN` first and then `BWS_ACCESS_TOKEN`, passing the selected token to `bws`. When
proxy or exec resolves the registry secret, fnox also resolves its configured keychain-backed
`BWS_ACCESS_TOKEN` dependency before invoking the BWS provider. Do not use inherited BWS
credentials; an ambient token could otherwise bypass this reviewed chain.

`BWS_ACCESS_TOKEN` has `env = false`, so it remains a provider dependency and is not injected into
`fnox exec` or proxy children. The template does not inject `FNOX_BWS_ACCESS_TOKEN` into those
children either. `STEPSECURITY_REGISTRY_KEY` is the only fnox secret name for the BWS registry key.
Client-specific environment names used by proxy rules or exec adapters are delivery names, not
additional fnox secrets or BWS entries. Its `env = "exec"` setting permits process-scoped exec
injection without shell activation or ordinary export. Do not add a device suffix to the stored
secret. Every required secret has `if_missing = "error"`. The operational commands also pass the
global `--if-missing error` flag before `proxy run` or `exec`; the explicit flag takes precedence
over `FNOX_IF_MISSING`.

Exec selection is explicit. Use `--only STEPSECURITY_REGISTRY_KEY` for every registry client whose
reviewed configuration references that canonical name. The proxy rule's `secret` field uses the same
name; no local alias mapping or second BWS entry is required.

Do not configure default or fallback values, and do not use declared-but-unset pending-only
declarations for required production credentials. A proxy pending secret can still start a child and
refuse the later request, so required secrets must resolve successfully before operational use. If a
missing-secret or sandbox initialization failure occurs after a fnox upgrade, stop and investigate
before operational use. Do not weaken `if_missing = "error"`, sandboxing, strict egress, or other
controls to make the command succeed.

The proxy table uses strict egress, sandboxing, and request auditing. The only added writable path
in the template is the npm cache. Keep that entry only if npm needs it, and add only other exact
cache, build-output, or toolchain paths required by the reviewed command. Do not make the whole home
directory or credential locations writable.

`[proxy] audit = true` sends request reports to stderr by default; it does not enable the persistent
audit log. If durable evidence is required, the reviewed global config must enable `[audit]` with
`enabled = true`. Inspect that log with `fnox audit --command proxy`. The same-user tamper and
missing-entry limits below still apply.

### Provision the OS store once

`BWS_ACCESS_TOKEN` is the per-device machine-account bootstrap token that authenticates `bws`, not a
downstream secret. Obtain it through the organization-approved protected bootstrap process and
configure `bws` for Windlass's Bitwarden EU service. Use a separate least-privilege BWS machine
account and token for each device. The shared service name `com.windlasstech.bws` is only a local
lookup namespace; it does not mean devices share a token.

The fnox `keychain` provider uses macOS Keychain, Windows Credential Manager, or a Linux Secret
Service over D-Bus. Provide an unlocked store and desktop session. Subsequent fnox reads on Linux
talk to Secret Service directly and do not require `secret-tool`; only the optional native
enrollment below uses it. Windows Credential Manager is usable for bootstrap, but the fnox sandbox
is unsupported on Windows.

Start without inherited `FNOX_BWS_ACCESS_TOKEN`, `BWS_ACCESS_TOKEN`, or `STEPSECURITY_REGISTRY_KEY`.
From the repository root, with default discovery loading the reviewed committed `fnox.toml`, enroll
a new token once per device:

```sh
fnox set BWS_ACCESS_TOKEN --provider keychain
```

Run this interactively with no `VALUE` argument and no piped standard input. Enter the token only at
fnox's hidden prompt. Never put it in a command argument, shell history, or file. Without
`--key-name`, fnox uses the secret name as the entry name. The command therefore stores the value
under the fixed account `BWS_ACCESS_TOKEN` in the `com.windlasstech.bws` service. Confirm that the
config still contains `value = "BWS_ACCESS_TOKEN"`, `env = false`, and no plaintext value after the
write.

The fixed account is a nonsecret local lookup key shared by the committed configuration, not a
shared credential. Each OS user's keychain holds that user's own per-device token under the same
account name. Do not replace the value with a per-user account or omit it. Secret `value` is a
literal entry name; fnox does not expand environment variables or templates in that field.

For native macOS Keychain enrollment, run:

```sh
security add-generic-password -a "BWS_ACCESS_TOKEN" -s "com.windlasstech.bws" -l "Windlass BWS Access Token" -w
```

Keep `-w` last so `security` prompts for the token without echoing it. Do not add `-U` during
initial enrollment; use it only when intentionally replacing the item during rotation. The `-a`
value must remain `BWS_ACCESS_TOKEN` to match `fnox.toml`.

For native GNU/Linux Secret Service enrollment, install `secret-tool` (`libsecret-tools` on Debian,
`libsecret` on Fedora/RHEL, or the distribution package that provides `/usr/bin/secret-tool`). Then
run:

```sh
secret-tool store --label="Windlass BWS Access Token" service com.windlasstech.bws username "BWS_ACCESS_TOKEN"
```

Enter the token only at the hidden TTY prompt. The `username` attribute is intentional: fnox's
Secret Service backend maps the configured account to `username`. The attribute value must remain
`BWS_ACCESS_TOKEN` to match `fnox.toml`.

An approved existing item is compatible only when its service is `com.windlasstech.bws` and its
account is `BWS_ACCESS_TOKEN`; no enrollment command is needed in that case. If an existing item
uses another account, migrate it through one of the reviewed hidden-prompt enrollment flows instead
of adding a per-user value to the committed config. Never copy or reveal the token during migration.
Lookup uses the service and account pair, not the visible label `Windlass BWS Access Token`; never
substitute that label for the account.

The OS store may request unlock or access approval. Headless and SSH sessions may not have a usable
store or approval prompt. Do not work around a denied prompt by exporting the token into a shell.
During later resolution, fnox reads this bootstrap secret before invoking the BWS provider, so the
same config supports both proxy and exec without a manual export.

## Machine Accounts and Project Access

Use a purpose-specific machine account for each authorized user's approved device or workload. Grant
read-only access by default and reserve read/write access for approved administration. Activity
under a shared machine account does not identify an individual authorized user, so do not share
machine accounts across authorized users or approved devices, and do not reuse them in CI.

Grant each authorized user's device-specific account read-only access only to the dedicated Windlass
registry project `20977823-c2c1-4665-91c2-b52a011ab6be`. That project must contain only the secrets
required by the approved fnox config, including `STEPSECURITY_REGISTRY_KEY` under the same BWS key
name and local fnox name. The built-in `bitwarden-sm` provider runs `bws secret list <project_id>`
and matches key names locally; it does not perform an isolated single-secret fetch. Treat the
project-wide list response as sensitive and keep unrelated secrets out of the project and each
account's access scope. Avoid duplicate key names because fnox uses the first matching result
returned by `bws`.

Machine accounts for authorized users' approved devices and the dedicated CI machine account may
have read-only access to the same dedicated registry project. This exposes the canonical
`STEPSECURITY_REGISTRY_KEY` to each approved machine account without duplicating the downstream
credential. Their BWS bootstrap access tokens remain distinct; do not copy an authorized member's
local token into CI.

## Inject Secrets for Local Commands

### Bind Credentials to the Approved Device

Use the device ID that Dev Machine Guard actually reports, not an arbitrary label. Managed
installations do not place the binary in the repository or guarantee that it is on `PATH`. With the
default loader installation on macOS or Linux, inspect the approved device's resolved identity from
any working directory:

```sh
"$HOME/.stepsecurity/bin/stepsecurity-dev-machine-guard" identity --json
```

With the default MSI installation on Windows, use PowerShell:

```powershell
& "$env:ProgramFiles\StepSecurity\stepsecurity-dev-machine-guard.exe" identity --json
```

The PowerShell call operator `&` invokes the quoted path. `%ProgramData%\StepSecurity` contains
configuration and data; it is not the default MSI executable directory.

For a custom loader installation root, replace `~/.stepsecurity` with the configured root and retain
the `bin/stepsecurity-dev-machine-guard` executable path. Use `./stepsecurity-dev-machine-guard`
only for a manually downloaded binary in the current directory.

Confirm that the returned `device_id` exactly matches the device record on the StepSecurity
**Devices** page. `STEPSEC_DEVICE_ID` is nonsecret attribution metadata, not a credential, and does
not grant access by itself. Register the resolved literal once in each device's per-user environment
so later shells inherit it. Do not commit the actual value to `fnox.toml`, project configuration, or
other repository files.

On macOS or Linux, add this line to `~/.zshrc` for zsh or the equivalent startup file for the
authorized user's shell:

```sh
export STEPSEC_DEVICE_ID="<resolved-device-id>"
```

Replace `<resolved-device-id>` with the literal `device_id`, not another variable reference. Open a
new shell, or source the edited startup file for the current shell. The startup file must be outside
the repository and owned by that OS user. Verify the inherited value:

```sh
printf '%s\n' "$STEPSEC_DEVICE_ID"
```

On Windows, register the current user's persistent environment value in PowerShell:

```powershell
[Environment]::SetEnvironmentVariable("STEPSEC_DEVICE_ID", "<resolved-device-id>", "User")
```

Open a new PowerShell session after the call; already-open processes do not receive the new value.
Verify it in the new session with `$env:STEPSEC_DEVICE_ID`.

Only the nonsecret Device ID may persist in these startup or user-environment locations. Never place
`BWS_ACCESS_TOKEN`, `STEPSECURITY_REGISTRY_KEY`, or the combined credential there. fnox continues to
resolve and deliver the registry key per command. If the agent uses an identity template, compare
the resolved `device_id`, not the template. Repeat the identity and Devices-record check after
provisioning or device-identity changes, and do not redirect identity output into repository files.

Keep the BWS `STEPSECURITY_REGISTRY_KEY` value as the raw, unsuffixed `<key>`. Only the runtime
credential presented by a client is `<key>::dev:<device-id>`. Never store the suffixed form in BWS
or write either form as a literal configuration value. This suffix provides request attribution, not
device authentication. It does not prove that a request came from approved hardware, and it must not
replace client authentication, device authorization, or registry policy.

Before any credentialed command, confirm that `STEPSEC_DEVICE_ID` in the approved process
environment still exactly matches the resolved `device_id`. Never run a registry client with a
missing, mismatched, or unresolved value. fnox's `if_missing` settings do not validate this external
variable, and upstream attribution is optional. Device-ID compliance therefore depends on the
provisioning, review, and audit procedures in this policy.

Start credentialed commands without inherited `FNOX_BWS_ACCESS_TOKEN`, `BWS_ACCESS_TOKEN`, or
`STEPSECURITY_REGISTRY_KEY`, including empty assignments. fnox's `env = false` prevents its own
injection of the BWS bootstrap token but does not remove credentials inherited from the parent
process. Use a clean, trusted session so an ambient credential cannot bypass the reviewed keychain
and BWS chain.

### Package Manager Configuration

Follow [Package Manager Configuration](./package-manager-configuration.md) for per-user registry
routing and client-specific procedures. External contributors retain their normal public registries
without that configuration.

### Default: credential proxy with sandbox

Proxy plus sandbox is the default for every eligible registry client, regardless of ecosystem. A
client is eligible when it can send the generated placeholder literally in one supported HTTP header
or query parameter and can honor the fnox proxy and CA settings. Run from the repository root with
the reviewed committed `fnox.toml` discovered by default, and request the sandbox even though the
reviewed config also enables it:

```sh
fnox --if-missing error proxy run --sandbox -- npm install --ignore-scripts --no-audit --no-fund
fnox --if-missing error proxy run --sandbox -- pnpm install --ignore-scripts
fnox --if-missing error proxy run --sandbox -- bun install --ignore-scripts
fnox --if-missing error proxy run --sandbox -- <reviewed-placeholder-compatible-client>
```

The package-manager examples preserve normal lockfile behavior and skip lifecycle scripts. Run
necessary reviewed lifecycle scripts separately without registry credentials where supported. npm's
`--no-audit` does not remove the repository's dependency-review or OSV controls. Any npm audit
operation needs separately reviewed methods; do not broaden install rules by default. Do not copy
npm-only flags to another client.

fnox resolves the keychain and BWS chain outside the child, starts a local authenticated HTTPS
proxy, and gives the client a generated `STEPSECURITY_REGISTRY_KEY` placeholder. For a header rule,
the client places that literal placeholder in the allowed header, which is `authorization` in the
template. It may add a scheme prefix and construct `<placeholder>::dev:<device-id>` without encoding
or transforming the placeholder. For a query rule, configure `query` instead of `header`; fnox
replaces the placeholder in that parameter and percent-encodes the real value. The two targets are
mutually exclusive within a rule.

A proxy rule's `env` defaults to the fnox secret name. If the client reads another environment
variable, set `env` to that exact delivery name in the reviewed rule, such as
`CARGO_REGISTRIES_STEPSECURITY_TOKEN` or `TF_TOKEN_registry_terraform_io`. This does not change the
canonical fnox secret name or require another BWS entry.

The proxy replaces the placeholder only when the request matches the exact approved registry host,
allowed method, and any configured path rule. Header substitution preserves a device suffix, so the
upstream credential is `<key>::dev:<device-id>`. fnox does not rewrite URL userinfo, URL paths, or
request bodies and does not decode or reconstruct Basic/base64 credentials. The raw key does not
enter the client process environment or the request emitted by the child; it is present in the
proxy's upstream request by design. Recheck this behavior after fnox upgrades.

Strict egress refuses unmatched destinations. The sandbox blocks direct network access, including
clients that ignore proxy variables, and hides fnox state plus common credential paths. The program
must honor the proxy and per-session CA environment variables. Do not disable TLS verification or
install the fnox CA as a system CA. If the client cannot use these settings, stop or use the trusted
exec fallback rather than weakening TLS or egress controls.

The sandbox permits writes to the working directory and temporary files by default, subject to
backend differences, plus only the reviewed paths in `sandbox_allow_write`. Its hidden-path list is
not exhaustive, and other home-directory content can remain readable. Add narrow read and write
restrictions where the repository needs them. For pnpm, apply the exact `auth.ini` restriction above
rather than exposing its parent directory.

For every client, inspect request audit output for expected injection and refusals. Look for
`injected=["STEPSECURITY_REGISTRY_KEY"]` for both metadata and applicable package-download requests.
Investigate missing injection or unexpected request destinations before operational use. A missing
audit entry alone does not prove that no connection occurred.

#### Scoped packages and registry paths

Any proxy rule with `paths` refuses encoded slashes such as `%2f`; fnox also refuses the related
encoded separators documented upstream. Scoped npm metadata uses an encoded slash. Use an
exact-host, GET-only rule without `paths` for that traffic, and do not claim that a path-constrained
rule supports scoped packages.

The template therefore omits `paths`. This allows the token on every GET path at the exact approved
registry host, not only package metadata and tarballs. That broader registry path scope requires an
explicit review, a least-privilege read-only registry credential, and an exact host with no
wildcard. Add another HTTP method only when the approved operation requires it, and review the
resulting capability separately. Run any npm audit operation as a separately reviewed command with
its own minimum methods rather than broadening install rules by default. Publishing and other write
operations are not authorized by this read path.

### Fallback: process-scoped exec

Use exec only for a trusted command when the authentication scheme cannot present a literal
placeholder in a supported header or query parameter, or when proxy plus sandbox is otherwise
unavailable or incompatible with the client. Do not choose exec solely because the client is outside
the npm ecosystem. Run it from the repository root with the reviewed committed `fnox.toml`
discovered by default. The npm, pnpm, and Bun configurations above all reference
`STEPSECURITY_REGISTRY_KEY`, so select that variable explicitly:

```sh
fnox --if-missing error exec --only STEPSECURITY_REGISTRY_KEY -- npm install --ignore-scripts --no-audit --no-fund
fnox --if-missing error exec --only STEPSECURITY_REGISTRY_KEY -- pnpm install --ignore-scripts
fnox --if-missing error exec --only STEPSECURITY_REGISTRY_KEY -- bun install --ignore-scripts
```

For an exec-only client, select the same canonical variable explicitly and put a reviewed
credential-adapter command inside exec:

```sh
fnox --if-missing error exec --only STEPSECURITY_REGISTRY_KEY -- <reviewed-exec-only-credential-adapter>
```

#### Exec-only adapter contract

An exec-only adapter is a reviewed command that implements all of these requirements:

- Read `STEPSECURITY_REGISTRY_KEY` and `STEPSEC_DEVICE_ID` only from its process environment, never
  from a secret-bearing argument, file, or standard input.
- Refuse to start the client when either required value is missing or unresolved. Preserve the exact
  resolved `device_id`, and use the fixed ecosystem-specific endpoint in
  [Package Manager Configuration](./package-manager-configuration.md#secure-registry-endpoints);
  Secure Registry endpoints do not vary by device or account.
- Construct the final credential in memory with the client-specific suffix and encoding. Keep raw
  and composed credentials out of command arguments, files, logs, shell traces, and diagnostics.
- Expose only the intended client variable, such as `UV_DEFAULT_INDEX` or `GOPROXY`, and unset the
  raw key before launching the client where feasible. Preserve all argument boundaries and avoid
  `eval` and string-based re-evaluation.
- Execute the reviewed client command, propagate its exit status, and perform no write operation
  other than the client's normal package-management activity.
- Remain within the same CODEOWNERS and pull-request review boundary as the client configuration.
  Changes to the adapter or its endpoint composition require review and validation.

An integration that cannot meet this contract remains blocked. The adapter's placeholder in the
commands above is not an executable provided by fnox or StepSecurity.

The canonical variable is an exec choice, not an automatic proxy rule. fnox supplies the raw secret
and does not itself perform URL encoding or client-specific JSON or URL composition. The reviewed
command inside exec must construct the client-specific credential in memory from
`STEPSECURITY_REGISTRY_KEY` and `STEPSEC_DEVICE_ID`, including the `<key>::dev:<device-id>` value
and any encoding or structure required by that client. It must keep both the raw and composed
credentials out of command arguments, files, and logs. Where feasible, it must unset the raw
`STEPSECURITY_REGISTRY_KEY` variable before launching the client and expose only the client-specific
runtime value required by the reviewed integration. An integration that cannot satisfy the in-memory
composition and argument/file prohibitions remains blocked. Any case where the raw variable cannot
be removed before client launch requires explicit review of that residual exposure.

For other ecosystem routing and client configuration, follow
[Dependency Security: Local Client Integration](./dependency-security.md#local-client-integration).

`--only` resolves the selected variable and its keychain/BWS dependencies without passing
`BWS_ACCESS_TOKEN` to the selected command. Unlike the proxy, exec places the actual raw registry
key in that command's environment. For npm, pnpm, and Bun, the client configuration appends the
validated device suffix. For an exec-only client, the reviewed adapter performs that composition as
described above. The selected command and its descendants can read, copy, transform, or disclose
credentials remaining in their environment. Other inherited credentials also remain available unless
separately removed. Start from a clean, trusted shell and run only reviewed code.

Do not wrap routine editors, development servers, tests, or other commands that do not need registry
access. Do not enable fnox shell activation to avoid explicit fnox proxy or exec commands.

## Local Threat Model and Platform Limits

Follow the [fnox security and threat model](https://fnox.jdx.dev/guide/security.html): trust and
review project config and code before running fnox, trust provider CLIs and plugins, pin shared
plugins to reviewed commits, grant provider credentials only necessary access, and never give
secrets to jobs running untrusted CI code. fnox does not protect secrets from a compromised
workstation or runner.

Apply that model to each local boundary:

- **Malicious repository or config edits.** A committed config co-versions policy with code, but it
  does not eliminate malicious checkout code, unreviewed working-tree changes, or unsafe global,
  parent, profile, local, or imported config. Review the loaded config and code before secret use.
  Organizational review is not runtime enforcement or sandboxing.
- **Unrelated shell children.** No shell activation keeps `STEPSECURITY_REGISTRY_KEY` out of
  editors, shells, and unrelated subprocesses. `env = false` similarly keeps the BWS bootstrap token
  out of command children. This reduces exposure; it does not remove credentials already inherited
  from a dirty parent environment.
- **Malicious credentialed children and lifecycle scripts.** Exec is environment injection, not
  sandboxing, and every descendant can read the real token. Proxy children receive placeholders but
  can issue any request allowed by the rules, alter the working tree, or arrange later execution
  outside the sandbox. Run only trusted code and minimize lifecycle scripts.
- **Same-user and host compromise.** A proxy without a sandbox is bypassable by same-user code,
  which can ignore proxy variables, read provider state, or call fnox itself. Proxy plus sandbox
  restricts direct networking and common credential paths, but it is not a VM and does not protect
  against a fully compromised same-user host, kernel, or sandbox implementation. The proxy password
  and output redaction are not security boundaries against such code.
- **Backend, lookup, cache, and log exposure.** BWS, `bws`, fnox, the OS store, and the registry
  remain trusted backends. The BWS project-wide list response, provider process memory, optional
  fnox daemon cache, and any enabled sync cache can retain sensitive material. Revoking vault access
  does not erase copies already resolved or a sync cache someone can still decrypt. Audit records
  omit values but expose request metadata, are not tamper-proof against the same user, and cannot
  record access that bypasses fnox. Redaction reduces accidental disclosure only.

Platform support changes the boundary:

- macOS uses `/usr/bin/sandbox-exec`, which Apple has deprecated but which still works for this fnox
  backend. The sandbox cannot hide other processes or Mach services, and Keychain remains reachable
  through its system service. It is not equivalent to a separate OS or VM.
- Linux requires Bubblewrap with unprivileged user namespaces or a supported Landlock backend and
  kernel. With Landlock, the working directory is read-only. Pre-create and list every writable
  directory in `sandbox_allow_write`; npm install cannot be assumed to work unchanged without
  repository-specific writable paths and verification. Distribution restrictions can prevent
  startup. fnox must fail before resolving secrets rather than fall back to an unsandboxed run;
  verify this behavior during rollout.
- Windows does not support the fnox sandbox. The proxy alone is not an isolation boundary there. Use
  trusted-command exec when that isolation is required, with the same reviewed-command and clean
  process-environment requirements as other platforms.

## Retrieve a Single Secret

Routine project commands must use the proxy or the selected exec flow. Do not use `fnox get`,
`fnox export`, `bws secret get`, or `bws secret list` for casual inspection: these paths can print
or export plaintext. A reviewed integration that needs one value may consume it in memory without
displaying, logging, or persisting it. Do not redirect BWS JSON responses to files.

## Create or Update Secrets

Only Windlass security owners or explicitly authorized secret administrators may create or update
downstream secrets. The documented BWS CLI create and edit forms accept secret values as
command-line arguments. The fnox `bitwarden-sm` provider also passes values to `bws` as arguments
for writes. Do not use these forms for interactive downstream-secret administration. Windlass
security owners and explicitly authorized secret administrators must use the Bitwarden web UI or an
approved SDK or administrative workflow that keeps values out of command arguments, process
listings, and logs. The hidden keychain enrollment for `BWS_ACCESS_TOKEN` is the only bootstrap
write in the default local flow.

## Token Lifecycle and CLI State

Bitwarden shows an access token only once; it cannot be retrieved later. Its default expiry is
**Never**. Windlass requires a bounded expiry wherever operationally feasible and planned rotation
for every token. Rotate a local token through the same
[secure provisioning flow](#provision-the-os-store-once), then review the config to ensure no value
was added. Do not leave old values in shell profiles or files.

Revoke affected tokens on compromise or offboarding. Existing authenticated BWS sessions may
continue for up to one hour after revocation, and encrypted CLI state files may preserve access
until session expiry. Resolved fnox daemon or sync copies are separate exposure paths. Assess which
downstream credentials were exposed and rotate them at the issuing service when incident scope
requires it; revoking BWS access does not revoke an npm token or copies already delivered.

## Appendix A: Integration Comparison

This appendix records why the operational path uses fnox rather than shell-wide loading or a larger
environment platform. "Shell + children" means every descendant can receive the value; it does not
imply that all such tools are insecure for every use case.

| Option                                                        | Content/revision trust                             | Secret recipient/exposure                           | Daily UX                            | Operational cost/maturity                 | Disposition                                |
| :------------------------------------------------------------ | :------------------------------------------------- | :-------------------------------------------------- | :---------------------------------- | :---------------------------------------- | :----------------------------------------- |
| direnv + custom BWS helper                                    | direnv hashes `.envrc`; helper reviewed separately | Shell + children get actual token                   | Automatic on `cd`                   | Custom OS helpers, jq, direnv             | Not adopted                                |
| mise alone                                                    | Config trust; paranoid mode ties trust to content  | Task/shell children, depending on config            | Integrated tools/tasks              | Low if already used; no credential proxy  | Keep for installs, not secret isolation    |
| fnox shell activation                                         | Manual config/code review; no revision gate found  | Shell + children get actual token                   | Automatic on `cd`                   | fnox + provider setup                     | Do not use for this policy                 |
| fnox exec                                                     | Reviewed committed config; no fnox revision gate   | Selected command + descendants get actual token     | Explicit per command                | Moderate; narrow and simple               | Trusted-command fallback                   |
| fnox proxy, no sandbox                                        | Same committed-config review requirement           | Child gets placeholder; same-user bypass remains    | Explicit; proxy-compatible clients  | Moderate; weak without isolation          | Not the default                            |
| fnox proxy + sandbox                                          | Same committed-config review requirement           | Child gets placeholder; proxy holds real token      | Explicit; OS/client checks required | Highest setup and verification cost       | Default for placeholder-compatible clients |
| [Shadowenv](https://shopify.github.io/shadowenv/trust/)       | Directory-path trust, not each content revision    | Shell + children; retrieval code is custom          | Automatic on `cd`                   | Shadowlisp and shell-hook operations      | Not adopted                                |
| [autoenv](https://github.com/hyperupcall/autoenv)             | Hash-authorizes `.env` content                     | Shell + children; arbitrary sourced code            | Automatic on `cd`                   | Simple, but broad shell-code exposure     | Not adopted                                |
| [zsh-autoenv](https://github.com/Tarrasch/zsh-autoenv)        | Hash-authorizes `.autoenv.zsh` content             | Shell + children; arbitrary sourced code            | Automatic on `cd`                   | Zsh-only; broad shell-code exposure       | Not adopted                                |
| [envoke](https://neirda24.github.io/envoke/trust/)            | SHA-256 content approval; edits revoke trust       | Shell + children; trust store copies config         | Automatic path rules                | Officially early development              | Not adopted                                |
| [pathrc](https://github.com/path-rc/pathrc)                   | Per-file SHA-256; changed files need approval      | Shell + children; age values decrypted in memory    | Automatic on `cd`                   | New tool plus age identity operations     | Not adopted                                |
| [Flox](https://flox.dev/docs/concepts/secrets-management)     | Review manifest, plugins, and activation hooks     | Active Flox shell/commands receive env values       | `flox activate`                     | Additional environment/plugin platform    | Not adopted                                |
| [devenv](https://devenv.sh/)                                  | Review Nix config, hooks, and SecretSpec           | Runtime command or configured shell receives values | `devenv shell` / `secretspec run`   | Additional Nix and SecretSpec stack       | Not adopted                                |
| [Hermit](https://cashapp.github.io/hermit/usage/get-started/) | Review environment config, hooks, and manifests    | Activated environment; no native secret proxy       | Shell hooks or explicit activation  | Separate toolchain; no BWS proxy boundary | Not adopted                                |

## Related Policies

- [Windlass security policy](../../SECURITY.md)
- [Package Manager Configuration](./package-manager-configuration.md)
- [Secure Registry](./dependency-security.md#secure-registry)
- [Secure Registry in GitHub Actions](./workflow-hardening.md#secure-registry-in-github-actions)

## References

- [fnox: Installation](https://fnox.jdx.dev/guide/installation.html)
- [fnox: Use an existing vault](https://fnox.jdx.dev/guide/existing-vault.html)
- [fnox: Security and threat model](https://fnox.jdx.dev/guide/security.html)
- [fnox: Config files](https://fnox.jdx.dev/guide/config-files.html)
- [fnox: Configuration reference](https://fnox.jdx.dev/reference/configuration.html)
- [fnox: Running commands](https://fnox.jdx.dev/guide/running-commands.html)
- [fnox: `fnox set`](https://fnox.jdx.dev/cli/set.html)
- [fnox: `fnox exec`](https://fnox.jdx.dev/cli/exec.html)
- [fnox: Credential proxy](https://fnox.jdx.dev/guide/proxy.html)
- [fnox: `fnox proxy run`](https://fnox.jdx.dev/cli/proxy/run.html)
- [fnox: OS keychain provider](https://fnox.jdx.dev/providers/keychain.html)
- [fnox: Bitwarden Secrets Manager provider](https://fnox.jdx.dev/providers/bitwarden-sm.html)
- [fnox: Audit log](https://fnox.jdx.dev/guide/audit.html)
- Apple `security(1)`: run `man security` on macOS.
- [GNOME libsecret secret-tool implementation](https://github.com/GNOME/libsecret/blob/main/tool/secret-tool.c)
- [Secret Service keyring service/username mapping](https://docs.rs/dbus-secret-service-keyring-store/latest/dbus_secret_service_keyring_store/#attributes)
- [mise: Automatic tool updates](https://mise.jdx.dev/dev-tools/#automatic-tool-updates)
- [mise: Minimum release age](https://mise.jdx.dev/security.html#minimum-release-age)
- [mise: Configuration trust](https://mise.jdx.dev/security.html#configuration-trust)
- [StepSecurity: Secure Registry Setup Guide](https://docs.stepsecurity.io/packages/secure-registry/setup-guide)
- [StepSecurity: Dev Machine Guard device identity](https://docs.stepsecurity.io/developer-machines/installation/script#setting-a-custom-device-id)
- [StepSecurity: macOS managed deployment](https://docs.stepsecurity.io/developer-machines/installation/script/mdm-deployment/macos#option-a-mdm-pushed-pppc-profile-recommended-for-fleets)
- [StepSecurity: Windows deployment validation](https://github.com/step-security/dev-machine-guard/blob/main/docs/deploying-via-sccm.md#validating-a-successful-deployment)
- [Bitwarden: Developer quick start](https://bitwarden.com/help/developer-quick-start.md)
- [Bitwarden: Secrets Manager CLI](https://bitwarden.com/help/secrets-manager-cli.md)
- [Bitwarden: Machine accounts](https://bitwarden.com/help/machine-accounts/)
- [Bitwarden: Projects](https://bitwarden.com/help/projects/)
- [Bitwarden: Access tokens](https://bitwarden.com/help/access-tokens/)
- [Bitwarden: GitHub Actions integration](https://bitwarden.com/help/github-actions-integration.md)
- [Bitwarden: `sm-action` v3.0.1 README](https://github.com/bitwarden/sm-action/blob/v3.0.1/README.md)
