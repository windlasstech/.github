# Secrets Management

> [!NOTE]  
> This page is part of the Windlass organization security policy. Start with
> [SECURITY.md](../../SECURITY.md).

This guide classifies credentials for every delivery mechanism, including native per-user
configuration, Dev Machine Guard, Bitwarden Secrets Manager (BWS), fnox, CI and service clients, and
artifact repository managers. It then provides the operational procedures for High and Moderate
secrets in BWS and fnox. The CI and service boundaries apply independently of local delivery.

**Treat unclassified secrets as High.** Classify a credential by what an unauthorized holder could
do, not by what the usual command does. These local protections apply only to authorized members
with approved local-secret access and devices.

## Risk Classification and Acceptance

### Assessment Factors

Record the owner, effective permissions, affected consumers, tier and rationale without recording
the value. Use the highest credible impact across privileges, data sensitivity and affected systems.

| Factor                   | What to check                                                                  |
| :----------------------- | :----------------------------------------------------------------------------- |
| Privileges               | Can the holder read private data, publish, deploy, administer, or sign?        |
| Data confidentiality     | Would disclosure expose private packages, source code, or customer records?    |
| Blast radius             | Which users, devices, repositories, ecosystems, and CI jobs share the value?   |
| Exploitability           | Can anyone replay it, or is another independent control required?              |
| Audit detectability      | Which misuse is logged? Can the caller supply or falsify attribution?          |
| Revocation and rotation  | How long and disruptive is invalidation and replacement for every consumer?    |
| Access frequency         | Is access occasional or part of routine development?                           |
| Adoption/bypass friction | Could manual steps encourage copying credentials or bypassing approved routes? |

Easy replay, weak detection or costly recovery can justify a higher tier. Consider access frequency
and friction only when choosing delivery **after classification**. Frequent use never lowers risk.

### Risk Tiers

| Classification          | Example impact                                        | Local protection                                                                                       |
| :---------------------- | :---------------------------------------------------- | :----------------------------------------------------------------------------------------------------- |
| High                    | Production writes, signing or sensitive data exposure | Isolation-first: keep the credential outside the consuming process wherever possible.                  |
| Moderate                | Limited changes to one test environment               | Command-scoped: supply only what a trusted command needs and account for its children.                 |
| Low                     | Limited misuse of a public read service               | Allow native managed configuration or literal per-user credentials only with explicit risk acceptance. |
| Nonsecret configuration | Attribution metadata that grants no access            | Persist as needed and verify integrity separately.                                                     |

### Low-Risk Local Persistence Boundary

Windlass security owners must accept the specific credential, storage locations and residual
exposure. A Low rating alone does not authorize persistence. Restrict files to the approved user;
this does not isolate the value from other processes running as that user. Never commit credentials.

### Secure Registry Assessment

**`STEPSECURITY_REGISTRY_KEY` is Low.** It permits read-only access to public packages and grants no
dashboard, policy management, write, publish or private-package access. Frequent use favors native
configuration. Windlass accepts literal device-suffixed credentials in approved per-user files and
the following residual risks:

- Same-user processes can read and copy the plaintext credential.
- A copied key can generate unauthorized or excessive traffic and pollute audit records. Clients
  supply attribution, so the records cannot prove device identity.
- Approved devices and trusted CI share the key and must coordinate rotation.

See [Dev Machine Guard](./dev-machine-guard.md) for configuration, identity checks and recovery.

### Revocation, Rotation, and Reassessment

On suspected exposure, stop use, notify the owner and revoke the credential at its issuer. Verify
replacement across authorized consumers and confirm the old value no longer works. Reassess after
incidents or changes to scope, consumers, detection or recovery. If the assessment no longer holds,
withdraw persistence approval and treat the credential as High pending review.

## Access and Delivery Boundaries

### Audience and Access Model

- **External contributors** follow the
  [external contributor path](../../CONTRIBUTING.md#external-contributor-path). They need no fnox
  setup and receive no BWS access token, other bootstrap token, or Organization secrets. Builds that
  require protected credentials remain restricted to authorized members or trusted Windlass-managed
  CI jobs.
- **Authorized Windlass members** may use BWS and fnox only on approved devices and within
  explicitly granted project scopes.
- **Repository maintainers** review changes and coordinate access requests. Membership or
  maintainership alone grants no credential or BWS project access.
- **Windlass security owners** approve access and may delegate secret administration to explicitly
  authorized administrators.
- **Trusted Windlass-managed CI jobs** receive only task-required credentials, never a member's
  local bootstrap token.

The [organization access model](../../SECURITY.md#audience-and-access-model) also applies.

### CI and Service Boundaries

Default to native GitHub encrypted secrets for credentials needed only in GitHub Actions. Restrict
shared Organization secrets to selected repositories, use repository secrets for repository-specific
credentials, and use environment secrets for protection rules or approval gates. Expose each secret
only to jobs that need it. Other CI systems and service clients must use their approved protected
secret facilities.

For secrets shared between local devices and trusted CI, use a dedicated CI machine account with
read-only access only to the required BWS projects. Store its bootstrap token as a native GitHub
encrypted secret named `BWS_ACCESS_TOKEN` at the narrowest appropriate scope. Never copy a member's
local token into CI or use a downstream credential as the bootstrap token.

Retrieve shared values with the pinned official action in a trusted job:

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

Windlass uses the Bitwarden EU cloud at `https://vault.bitwarden.eu`. Always specify
`cloud_region: eu`; the default is `us`. Do not use the self-hosted `base_url`, `identity_url`, or
`api_url` overrides to select the EU cloud.

Both `access_token` and `secrets` are required. Each mapping selects a secret by UUID. With
`set_env: true`, later steps in the same job receive masked environment variables. The action also
exposes step outputs. Masking only redacts logs. Minimize subsequent steps and never expose
credentials to untrusted pull-request code, logs, artifacts, repository files, or other persistent
storage. If a client requires a temporary credential file on an ephemeral runner, restrict it to
that runner and remove it in an `if: always()` cleanup step.

Preserve authentication, routing, verification, and [workflow hardening](./workflow-hardening.md)
controls. For block-mode egress, determine the required Bitwarden endpoints from the pinned action's
configuration and audit telemetry before adding them to the allow-list.

### Local Secret Handling

Never put literal High or Moderate secrets in configuration files, `.env` files, shell profiles,
scripts, documentation, shell history, or command arguments. Do not manually assign them to
environment variables, print them, log them, or write them to repository files, even ignored ones.
List names only in `.env.example`. Check dotenv precedence so files cannot override injected values
or redirect credentials.

Use fnox's built-in `bitwarden-sm` provider, not custom helpers or direnv scripts. Neither High nor
Moderate secrets are eligible for shell activation. Start enrollment and every command in a clean
shell without inherited `FNOX_BWS_ACCESS_TOKEN`, `BWS_ACCESS_TOKEN`, or downstream credentials. fnox
does not clear inherited values.

### Machine Accounts and Project Access

Provision a separate least-privilege machine account and token for each authorized user's approved
device and each workload. Never share accounts across users, devices, or CI. Shared accounts prevent
individual attribution. Grant read-only access only to required projects. Reserve writes for
approved administration.

Separate projects by access needs. The provider runs `bws secret list <project_id>` and matches key
names locally, not by secret UUID. Treat the entire response as sensitive. Keep unrelated secrets
out of each project and use unique key names because the first match wins. Device and CI accounts
may read the same Secure Registry project because both need the same downstream key. Sharing that
project does not permit sharing the machine account or bootstrap token: each device and workload
must retain its own account and token.

## Local Secret Operations

### Bootstrap Authentication

#### Install fnox and the provider CLI

For High or Moderate access, install fnox per OS user on each approved machine, not system-wide or
in the project. Set the following in the user's global `~/.config/mise/config.toml`:

```toml
[settings]
minimum_release_age = "7d"

[tools]
fnox = { version = "latest", auto_update = true }
```

Install the official `bws` CLI on a trusted `PATH`, configure it for Windlass's Bitwarden EU
service, and verify the effective setup before enrollment:

```sh
mise install fnox@latest
mise config explain
mise ls --current
mise doctor
fnox --version
bws --version
```

Global auto-update checks run when due on shim or `mise exec` launch and at mise shell prompts, not
on mise tasks or during offline, CI, or locked operation. The seven-day delay filters releases; it
does not guarantee an update or establish safety. Check `mise doctor` for failures. Stop secret use
if the installed version is revoked, vulnerable, or disallowed. Apply the same review and update
controls to provider CLIs and plugins.

Only with explicit security-owner approval for an emergency update, run
`mise upgrade --minimum-release-age 0s fnox` once. Never change the persistent cooldown or add a
permanent exclusion.

#### Review the committed configuration

The following examples are non-operational templates for participating repositories that handle High
or Moderate secrets. This repository currently has no root `fnox.toml` because no such local secrets
are configured here. A participating repository commits a reviewed root `fnox.toml` with references
and nonsecret settings only; do not treat this guide as requiring that file where none is needed.
Before resolving secrets, review the checkout, working tree, and all loaded files, imports,
providers, plugins, and rules. CODEOWNERS and pull-request review do not enforce runtime approval or
provide isolation.

Check the global `$FNOX_CONFIG_DIR/config.toml` (default `~/.config/fnox/config.toml`), parent and
current directories, `fnox.<profile>.toml`, `fnox.local.toml`, and imports. Later and closer layers
can override earlier ones; local overrides take precedence over profiles and base configuration.
From the reviewed repository root, list loaded files and validate effective proxy rules without
resolving secrets:

```sh
fnox config-files
fnox proxy rules
```

Use only the template for the secret's tier, replacing placeholders with reviewed references rather
than credentials. For Moderate command-scoped delivery:

```toml
env = "exec"

[providers.keychain]
type = "keychain"
service = "com.windlasstech.bws"

[providers.bws]
type = "bitwarden-sm"
project_id = "<BWS_PROJECT_ID>"

[secrets]
BWS_ACCESS_TOKEN = { provider = "keychain", value = "BWS_ACCESS_TOKEN", if_missing = "error", env = false }
MODERATE_TOKEN = { provider = "bws", value = "<MODERATE_BWS_KEY>", if_missing = "error" }
```

For High isolation-first delivery:

```toml
env = "exec"

[providers.keychain]
type = "keychain"
service = "com.windlasstech.bws"

[providers.bws]
type = "bitwarden-sm"
project_id = "<BWS_PROJECT_ID>"

[secrets]
BWS_ACCESS_TOKEN = { provider = "keychain", value = "BWS_ACCESS_TOKEN", if_missing = "error", env = false }
HIGH_TOKEN = { provider = "bws", value = "<HIGH_BWS_KEY>", if_missing = "error", env = false }

[proxy]
egress = "strict"
sandbox = true
audit = true

[[proxy.rules]]
secret = "HIGH_TOKEN"
domain = "<APPROVED_SERVICE_HOST>"
header = "authorization"
methods = ["GET"]
paths = ["/<APPROVED_PATH>"]
```

Keep `env = "exec"` for Moderate secrets. The High downstream entry has `env = false`, excluding it
from exec and shell injection while allowing its independently named proxy rule to resolve it. Never
select a High secret for exec. Keep the High-risk `BWS_ACCESS_TOKEN` provider-only with
`env = false`. fnox resolves it from the keychain for `bws`. The provider checks
`FNOX_BWS_ACCESS_TOKEN` before `BWS_ACCESS_TOKEN`, so inherited tokens can bypass the reviewed
lookup.

Require `if_missing = "error"` and explicit `--if-missing error`. Do not override with
`FNOX_IF_MISSING`, defaults, fallbacks, or pending-only declarations. A pending proxy secret can
allow the child to start before rejecting a request. Stop on missing values or sandbox failures and
investigate rather than weakening controls.

#### Provision the OS store once

Obtain the device's bootstrap token through the approved protected process. Use an unlocked macOS
Keychain, Windows Credential Manager, or Linux Secret Service over D-Bus. Headless or SSH sessions
may lack an approval prompt. Never export the token to work around a denied or unavailable prompt.

From the reviewed repository root, enroll the token once per device:

```sh
fnox set BWS_ACCESS_TOKEN --provider keychain
```

Use the hidden interactive prompt with no value argument, pipe, or `--key-name`. Confirm the
configuration still contains `value = "BWS_ACCESS_TOKEN"`, `env = false`, and no plaintext. The
fixed account `BWS_ACCESS_TOKEN` and service `com.windlasstech.bws` identify the user's local entry,
not a shared token. The account is literal, not a template or display label. Reuse an approved item
only if both fields match; otherwise re-enroll securely without exposing the old token.

For native macOS enrollment, keep `-w` last for the hidden prompt. Use `-U` only for intentional
replacement during rotation:

```sh
security add-generic-password -a "BWS_ACCESS_TOKEN" -s "com.windlasstech.bws" -l "Windlass BWS Access Token" -w
```

For native Linux enrollment, install `secret-tool` and enter the token only at the hidden TTY
prompt. The backend maps the account to `username`. Subsequent fnox reads use Secret Service
directly:

```sh
secret-tool store --label="Windlass BWS Access Token" service com.windlasstech.bws username "BWS_ACCESS_TOKEN"
```

### Inject Secrets for Local Commands

Run only reviewed commands from the trusted repository root. Recheck the effective configuration and
test with nonsecret data after configuration changes or upgrades.

#### Use Isolation First for High-Risk Secrets

Use a verified credential proxy with an OS sandbox. Confirm the client gets only a placeholder,
direct network access is blocked, and sandbox initialization fails closed before secret resolution.
If the platform or client cannot meet these requirements, stop. Do not fall back to exec or an
unsandboxed proxy.

```text
fnox --if-missing error proxy run --sandbox -- <reviewed-placeholder-compatible-client>
```

The client must honor the proxy and per-session CA settings. Never disable TLS verification or
install the CA system-wide. Use strict egress and restrict substitution to the exact approved host,
methods, and paths. In the example, the client sends the literal placeholder in the authorization
header. Only the proxy adds the real credential to the matching upstream request. Do not assume
substitution in request bodies, URL paths, userinfo, or encoded credentials.

Review request reports for expected injection, refusals, and unexpected destinations.
`[proxy] audit = true` reports to stderr, not a persistent log. If durable evidence is required,
enable `[audit]` with `enabled = true` in reviewed global configuration and inspect it with
`fnox audit --command proxy`. A missing entry does not prove no connection occurred.

#### Use Command-Scoped Exec

For Moderate secrets, select only the required name for one trusted command:

```text
fnox --if-missing error exec --only MODERATE_TOKEN -- <reviewed-command>
```

`--only` resolves the selected secret and provider dependencies without injecting the bootstrap
token. The command and its descendants receive the raw Moderate value. Do not wrap unrelated
editors, servers, tests, or lifecycle scripts.

### Local Threat Model and Platform Limits

Follow the [fnox threat model](https://fnox.jdx.dev/guide/security.html). Trust only reviewed code,
provider CLIs, and plugins. Pin shared plugins to reviewed commits. fnox cannot protect a
compromised workstation or runner.

- **Child processes:** Exec is not isolation. A sandboxed child can still make any permitted
  request, modify writable files, or arrange later execution. Review working-directory and
  temporary-file access. Allow only necessary paths in `sandbox_allow_write`. Never grant broad
  home-directory or credential-store writes. Other home files may remain readable.
- **Same-user access:** Without a sandbox, processes can ignore proxy settings, read provider state,
  or invoke fnox. A sandbox is not a VM. Neither the proxy password nor output redaction protects
  against a compromised host, kernel, or sandbox.
- **Providers and caches:** Trust boundaries include BWS, `bws`, fnox, the OS store, and the
  receiving service. Project responses, provider memory, daemon caches, and decryptable sync caches
  can retain sensitive material. Audit metadata can reveal activity; same-user processes can tamper
  with logs or bypass fnox.
- **macOS:** The deprecated `/usr/bin/sandbox-exec` backend cannot hide other processes or Mach
  services. Keychain remains reachable through its system service.
- **Linux:** Require Bubblewrap with unprivileged user namespaces or a supported Landlock backend
  and kernel. Landlock makes the working directory read-only. Pre-create and explicitly allow each
  required writable directory. Distribution restrictions may prevent startup.
- **Windows:** Keychain bootstrap is available, but the fnox sandbox is not. Use an approved
  isolation environment for High-risk commands.

### Retrieve a Single Secret

Use the tier's command above. Do not inspect plaintext with `fnox get`, `fnox export`,
`bws secret get`, or `bws secret list`. Never redirect BWS JSON to files.

## Secret Administration and Lifecycle

### Create or Update Secrets

Only security owners or explicitly authorized administrators may change downstream secrets. Use the
Bitwarden web UI or an approved SDK or administrative workflow that keeps values out of arguments,
process listings, and logs. Do not use interactive `bws` create/edit forms or fnox `bitwarden-sm`
writes that pass values as arguments. The hidden keychain enrollment is for bootstrap only.

### Token Lifecycle and CLI State

Bitwarden displays a token only once and defaults to **Never** expiring. Set bounded expiry wherever
feasible and plan rotation for every token. Rotate local tokens through
[OS store enrollment](#provision-the-os-store-once), check the configuration for accidental
plaintext, and revoke replaced tokens. Rotate CI tokens separately in the protected CI store.

On compromise or offboarding, revoke affected tokens and remove obsolete project grants and local
keychain entries. Stop affected jobs and sessions and clear CLI state and daemon or sync caches.
Existing BWS sessions and encrypted CLI state may preserve access for up to one hour after
revocation. Revoking BWS access does not invalidate delivered credentials. Assess exposure and
rotate affected downstream credentials at the issuing service.

## Appendix A: Integration Comparison

| Method                     | Who receives the real value                                   | Approved local use           |
| :------------------------- | :------------------------------------------------------------ | :--------------------------- |
| fnox keychain              | Provider chain only                                           | BWS bootstrap                |
| fnox exec with `--only`    | Selected command and descendants                              | Moderate                     |
| fnox proxy + sandbox       | Proxy and approved upstream service; child gets a placeholder | High, after isolation checks |
| fnox proxy without sandbox | Proxy; child can bypass controls                              | Not approved                 |

## References

- [fnox: Installation](https://fnox.jdx.dev/guide/installation.html)
- [fnox: Use an existing vault](https://fnox.jdx.dev/guide/existing-vault.html)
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
- [Bitwarden: Developer quick start](https://bitwarden.com/help/developer-quick-start.md)
- [Bitwarden: Secrets Manager CLI](https://bitwarden.com/help/secrets-manager-cli.md)
- [Bitwarden: Machine accounts](https://bitwarden.com/help/machine-accounts/)
- [Bitwarden: Projects](https://bitwarden.com/help/projects/)
- [Bitwarden: Access tokens](https://bitwarden.com/help/access-tokens/)
- [Bitwarden: GitHub Actions integration](https://bitwarden.com/help/github-actions-integration.md)
- [Bitwarden: `sm-action` v3.0.1 README](https://github.com/bitwarden/sm-action/blob/v3.0.1/README.md)
