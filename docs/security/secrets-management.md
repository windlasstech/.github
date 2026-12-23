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

Use fnox for local secret retrieval and delivery. Do not create a custom BWS helper or use direnv
`.envrc` files for this flow. jq is not required. The only interactive value entry in the default
flow is the hidden fnox prompt for the per-device BWS bootstrap token described below.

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

The `7d` minimum release age filters moving `latest` candidates. It is an eligibility delay, not a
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

The official `bws` CLI must be on a trusted `PATH` for the `bitwarden-sm` provider. Verify both CLIs
before enrollment:

```sh
fnox --version
bws --version
```

Keep provider CLIs and any fnox plugins under the same review and update controls as fnox itself.

### Review the committed configuration

Participating repositories commit a reviewed `fnox.toml` at the repository root. Following
[fnox's guidance for using an existing vault](https://fnox.jdx.dev/guide/existing-vault.html), the
file contains provider, vault, item, and field references plus non-secret configuration only, never
secret values. Authorized members use their approved per-device credentials and run explicit fnox
commands from the repository root with default configuration discovery. Automatic discovery for
these explicit commands is allowed, but Windlass's prohibition on fnox shell activation for Windlass
secrets remains.

No fnox content-revision approval gate was found during policy review. CODEOWNERS and pull-request
review are organizational change controls, not a fnox-enforced content-revision approval gate,
runtime approval mechanism, or sandbox. Members must use trusted reviewed checkouts and review the
current working tree plus every loaded layer, import, provider, plugin, and rule before secret use.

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

Start with this template and replace only the documented placeholders through the approved review
flow. Commit the reviewed result as `fnox.toml` at the repository root. Use a separate configuration
for each narrow BWS project and registry scope:

```toml
[providers.keychain]
type = "keychain"
service = "com.windlasstech.bws"

[providers.bws]
type = "bitwarden-sm"
project_id = "<DEDICATED_BWS_PROJECT_ID>"

[secrets]
BWS_ACCESS_TOKEN = { provider = "keychain", value = "BWS_ACCESS_TOKEN", if_missing = "error", env = false }
NPM_TOKEN = { provider = "bws", value = "STEPSECURITY_REGISTRY_KEY", if_missing = "error", env = "exec" }

[proxy]
egress = "strict"
sandbox = true
audit = true
sandbox_allow_write = ["~/.npm"]

[[proxy.rules]]
secret = "NPM_TOKEN"
domain = "<APPROVED_REGISTRY_HOST>"
header = "authorization"
methods = ["GET"]
# Deliberately no paths: scoped npm metadata contains encoded slashes.
```

`BWS_ACCESS_TOKEN` has `env = false`, so it remains a provider dependency and is not injected into
`fnox exec` or proxy children. `NPM_TOKEN` has `env = "exec"`, which permits process-scoped exec
injection without shell activation or ordinary export, while still allowing the proxy rule to
resolve it. Both required secrets have `if_missing = "error"`. The operational commands also pass
the global `--if-missing error` flag before `proxy run` or `exec`; the explicit flag takes
precedence over `FNOX_IF_MISSING`. Do not configure default or fallback values, and do not use
declared-but-unset pending-only declarations for required production credentials. A proxy pending
secret can still start a child and refuse the later request, so required secrets must resolve
successfully before operational use. If a missing-secret or sandbox initialization failure occurs
after a fnox upgrade, stop and investigate before operational use. Do not weaken
`if_missing = "error"`, sandboxing, strict egress, or other controls to make the command succeed.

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
Service over D-Bus. Provide an unlocked store and desktop session. Linux does not require the old
`secret-tool` helper. Windows Credential Manager is usable for bootstrap, but the fnox sandbox is
unsupported on Windows.

Start without inherited `FNOX_BWS_ACCESS_TOKEN`, `BWS_ACCESS_TOKEN`, or `NPM_TOKEN`. From the
repository root, with default discovery loading the reviewed committed `fnox.toml`, enroll the token
once per device:

```sh
fnox set BWS_ACCESS_TOKEN --provider keychain
```

Run this interactively with no `VALUE` argument and no piped standard input. Enter the token only at
fnox's hidden prompt. Never put it in a command argument, shell history, or file. The command stores
the value under the `BWS_ACCESS_TOKEN` account in the `com.windlasstech.bws` service. Confirm that
the config still contains `env = false` and no plaintext value after the write.

The OS store may request unlock or access approval. Headless and SSH sessions may not have a usable
store or approval prompt. Do not work around a denied prompt by exporting the token into a shell.
During later resolution, fnox reads this bootstrap secret before invoking the BWS provider, so the
same config supports both proxy and exec without a manual export.

## Machine Accounts and Project Access

Use a purpose-specific machine account for each authorized user's approved device or workload. Grant
read-only access by default and reserve read/write access for approved administration. Activity
under a shared machine account does not identify an individual authorized user, so do not share
machine accounts across authorized users or approved devices, and do not reuse them in CI.

Grant each authorized user's device-specific account access only to its dedicated BWS project. That
project must contain only the secrets required by the approved fnox config, including the canonical
`STEPSECURITY_REGISTRY_KEY` that fnox exposes locally as `NPM_TOKEN`. `NPM_TOKEN` is only the local
variable name, not a second BWS key. The fnox `bitwarden-sm` provider runs
`bws secret list <project_id>` and matches key names locally; it does not perform an isolated
single-secret fetch. Treat the project-wide list response as sensitive and keep unrelated secrets
out of the project and the account's access scope. Avoid duplicate key names because fnox uses the
first matching result returned by `bws`.

Machine accounts for authorized users' approved devices and the dedicated CI machine account may
have read-only access to the same dedicated registry project. This exposes the canonical
`STEPSECURITY_REGISTRY_KEY` to each approved machine account without duplicating the downstream
credential. Their BWS bootstrap access tokens remain distinct; do not copy an authorized member's
local token into CI.

## Inject Secrets for Local Commands

Keep npm registry routing and credentials indirect. The project `.npmrc` may contain only the
approved registry URL and a registry-scoped environment reference, never a literal token:

```ini
registry=<APPROVED_REGISTRY_URL>
//<APPROVED_REGISTRY_SCOPE>:_authToken=${NPM_TOKEN}
```

Define `<APPROVED_REGISTRY_URL>` and the matching `<APPROVED_REGISTRY_SCOPE>` from the Secure
Registry Setup Guide in [Dependency Security](./dependency-security.md#secure-registry), including
each required trailing slash. The registry URL routes package resolution; the auth scope alone does
not route metadata or tarball requests. This template is not a usable endpoint. Do not invent a
Secure Registry host or path, and never substitute a public registry host unless organization policy
explicitly approves sending the token there. During rollout, verify both metadata and tarball Policy
Evaluations against the approved registry.

npm expands `${NPM_TOKEN}` when it reads `.npmrc`. Under exec, that value is the actual token. Under
the proxy, it is the generated placeholder until fnox processes a matching request. The project
`.npmrc` remains readable and usable inside the sandbox, while the user `~/.npmrc` is hidden. Review
all other npm config layers and keep literal credentials out of every layer. Other clients must
support equivalent indirection, the standard proxy and CA variables, and the approved method rules.

The operational proxy and exec install examples below use `--ignore-scripts --no-audit --no-fund`
and preserve normal lockfile behavior. Run necessary reviewed lifecycle scripts separately without
registry credentials where supported. `--no-audit` does not remove the repository's
dependency-review or OSV controls. Any npm audit operation needs separately reviewed methods; do not
broaden install rules by default.

### Preferred: credential proxy with sandbox

The successful synthetic PoC recorded below supports fnox proxy plus sandbox as the preferred local
path for eligible npm registry commands. Each repository must still pass the rollout checks against
its approved Secure Registry before adoption. Run from the repository root with the reviewed
committed `fnox.toml` discovered by default, and request the sandbox even though the reviewed config
also enables it:

```sh
fnox --if-missing error proxy run --sandbox -- npm install --ignore-scripts --no-audit --no-fund
```

fnox resolves the keychain and BWS chain outside the child, starts a local authenticated HTTPS
proxy, and gives npm a generated `NPM_TOKEN` placeholder. It substitutes the real token only in the
`authorization` header of a request matching the exact approved registry host, allowed method, and
any configured path rule. The actual token never enters the npm process environment or the child's
network traffic. The child can still perform every operation the rule permits.

Strict egress refuses unmatched destinations. The sandbox blocks direct network access, including
clients that ignore proxy variables, and hides fnox state plus common credential paths. The program
must honor the proxy and per-session CA environment variables. Do not disable TLS verification or
install the fnox CA as a system CA. If the client cannot use these settings, stop or use the trusted
exec fallback rather than weakening TLS or egress controls.

The sandbox permits writes to the working directory and temporary files by default, subject to
backend differences, plus only the reviewed paths in `sandbox_allow_write`. Its hidden-path list is
not exhaustive, and other home-directory content can remain readable. Add narrow read and write
restrictions where the repository needs them. Inspect request audit output for expected injection
and refusals; a missing audit entry alone does not prove that no connection occurred.

### Scoped packages and registry paths

Any proxy rule with `paths` refuses encoded slashes such as `%2f`; fnox also refuses the related
encoded separators documented upstream. Scoped npm metadata uses an encoded slash, so the PoC
confirmed that `@babel/code-frame` metadata failed with path-constrained rules and succeeded with an
exact-host, GET-only rule. Do not claim that a path-constrained rule supports scoped packages.

The template therefore omits `paths`. This allows the token on every GET path at the exact approved
registry host, not only package metadata and tarballs. That broader registry path scope requires an
explicit review, a least-privilege read-only registry credential, and an exact host with no
wildcard. Add another HTTP method only when the approved operation requires it, and review the
resulting capability separately. Run any npm audit operation as a separately reviewed command with
its own minimum methods rather than broadening install rules by default. Publishing and other write
operations are not authorized by this read path.

### Fallback: process-scoped exec

Use exec only for a trusted command when proxy plus sandbox is unavailable or the client is
incompatible. Run it from the repository root with the reviewed committed `fnox.toml` discovered by
default:

```sh
fnox --if-missing error exec --only NPM_TOKEN -- npm install --ignore-scripts --no-audit --no-fund
```

`--only` resolves `NPM_TOKEN` and its keychain/BWS dependencies without passing `BWS_ACCESS_TOKEN`
to npm. Unlike the proxy, this command places the actual `NPM_TOKEN` in the npm process environment,
where npm, lifecycle scripts, and other descendants can read, copy, transform, or disclose it. Other
inherited credentials also remain available unless separately removed. Start from a clean, trusted
shell and run only reviewed code.

Do not wrap routine editors, development servers, tests, or other commands that do not need registry
access. Do not enable fnox shell activation to avoid the explicit wrapper.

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
- **Unrelated shell children.** No shell activation keeps `NPM_TOKEN` out of editors, shells, and
  unrelated subprocesses. `env = false` similarly keeps the BWS bootstrap token out of command
  children. This reduces exposure; it does not remove credentials already inherited from a dirty
  parent environment.
- **Malicious credentialed children and lifecycle scripts.** Exec is environment injection, not
  sandboxing, and every descendant can read the real token. Proxy children receive placeholders but
  can issue any request allowed by the rules, alter the working tree, or arrange later execution
  outside the sandbox. Run only trusted code and minimize lifecycle scripts.
- **Same-user and host compromise.** A proxy without a sandbox is bypassable by same-user code,
  which can ignore proxy variables, read provider state, or call fnox itself. Proxy plus sandbox
  restricts direct networking and common credential paths, but it is not a VM and does not protect
  against a fully compromised same-user host, kernel, or sandbox implementation. The proxy password
  and output redaction are not security boundaries against such code.
- **Backend, list, cache, and log exposure.** BWS, `bws`, fnox, the OS store, and the registry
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
- Windows does not support the fnox sandbox. The proxy alone is not an isolation boundary there, so
  only the trusted-command exec fallback is eligible under this policy.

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

## Validation evidence

- **Date:** 12026-12-22
- **Environment:** fnox 1.52.0, Node 24.20.0, npm 11.19.0, macOS arm64 with `/usr/bin/sandbox-exec`.

This synthetic PoC is evidence for the recorded environment only. It is not validation of an
external-contributor workflow or a production integration.

The PoC ran successfully in an isolated temporary directory using only a synthetic invalid marker as
the stand-in for a real token. It used the public registry and no real credentials. It verified:

- The child environment contained the generated placeholder; the synthetic real-token marker and BWS
  variables were absent.
- `npm view is-number` succeeded and the proxy audit recorded `injected=["NPM_TOKEN"]`.
- Scoped `@babel/code-frame` metadata succeeded only with the exact-host, GET-only rule; a
  path-constrained rule rejected its encoded slash.
- `npm install --ignore-scripts --no-audit --no-fund --package-lock=false` succeeded, with audit
  evidence of injection for both package metadata and the tarball request.
- A direct request succeeded in the no-sandbox control, while the equivalent direct request failed
  inside the sandbox.
- Wrong-method, wrong-path, and wrong-host requests were refused.
- In the tested required-secret configuration, a missing secret exited with status 1 before npm
  started. This pre-launch result does not cover every proxy missing-secret case: a
  declared-but-unset pending secret can start a child and have its later request refused.

The `--package-lock=false` flag above was isolated-PoC-only and is not operational guidance. The
operational examples retain normal lockfile behavior.

These are explicit limits, not untested claims of coverage: no real BWS/keychain chain, production
Secure Registry, Linux environment, publish operation, or lifecycle-script behavior was tested.
Public-registry success proves routing and injection only, not authorization or compatibility with
the approved private registry. Per-repository verification against the approved Secure Registry is
required before rollout, including its exact host, read paths, methods, TLS/proxy behavior, cache
permissions, and failure cases.

## Appendix A: Candidate Comparison

This appendix records why the operational path uses fnox rather than shell-wide loading or a larger
environment platform. "Shell + children" means every descendant can receive the value; it does not
imply that all such tools are insecure for every use case.

| Candidate                                                     | Content/revision trust                             | Secret recipient/exposure                           | Daily UX                            | Operational cost/maturity                 | Disposition                               |
| :------------------------------------------------------------ | :------------------------------------------------- | :-------------------------------------------------- | :---------------------------------- | :---------------------------------------- | :---------------------------------------- |
| direnv + custom BWS helper                                    | direnv hashes `.envrc`; helper reviewed separately | Shell + children get actual token                   | Automatic on `cd`                   | Custom OS helpers, jq, direnv             | Not adopted                               |
| mise alone                                                    | Config trust; paranoid mode ties trust to content  | Task/shell children, depending on config            | Integrated tools/tasks              | Low if already used; no credential proxy  | Keep for installs, not secret isolation   |
| fnox shell activation                                         | Manual config/code review; no revision gate found  | Shell + children get actual token                   | Automatic on `cd`                   | fnox + provider setup                     | Do not use for this policy                |
| fnox exec                                                     | Reviewed committed config; no fnox revision gate   | Selected command + descendants get actual token     | Explicit per command                | Moderate; narrow and simple               | Trusted-command fallback                  |
| fnox proxy, no sandbox                                        | Same committed-config review requirement           | Child gets placeholder; same-user bypass remains    | Explicit; proxy-compatible clients  | Moderate; weak without isolation          | Not the default                           |
| fnox proxy + sandbox                                          | Same committed-config review requirement           | Child gets placeholder; proxy holds real token      | Explicit; OS/client checks required | Highest setup and verification cost       | Preferred after PoC and repo verification |
| [Shadowenv](https://shopify.github.io/shadowenv/trust/)       | Directory-path trust, not each content revision    | Shell + children; retrieval code is custom          | Automatic on `cd`                   | Shadowlisp and shell-hook operations      | Not adopted                               |
| [autoenv](https://github.com/hyperupcall/autoenv)             | Hash-authorizes `.env` content                     | Shell + children; arbitrary sourced code            | Automatic on `cd`                   | Simple, but broad shell-code exposure     | Not adopted                               |
| [zsh-autoenv](https://github.com/Tarrasch/zsh-autoenv)        | Hash-authorizes `.autoenv.zsh` content             | Shell + children; arbitrary sourced code            | Automatic on `cd`                   | Zsh-only; broad shell-code exposure       | Not adopted                               |
| [envoke](https://neirda24.github.io/envoke/trust/)            | SHA-256 content approval; edits revoke trust       | Shell + children; trust store copies config         | Automatic path rules                | Officially early development              | Not adopted                               |
| [pathrc](https://github.com/path-rc/pathrc)                   | Per-file SHA-256; changed files need approval      | Shell + children; age values decrypted in memory    | Automatic on `cd`                   | New tool plus age identity operations     | Not adopted                               |
| [Flox](https://flox.dev/docs/concepts/secrets-management)     | Review manifest, plugins, and activation hooks     | Active Flox shell/commands receive env values       | `flox activate`                     | Additional environment/plugin platform    | Not adopted                               |
| [devenv](https://devenv.sh/)                                  | Review Nix config, hooks, and SecretSpec           | Runtime command or configured shell receives values | `devenv shell` / `secretspec run`   | Additional Nix and SecretSpec stack       | Not adopted                               |
| [Hermit](https://cashapp.github.io/hermit/usage/get-started/) | Review environment config, hooks, and manifests    | Activated environment; no native secret proxy       | Shell hooks or explicit activation  | Separate toolchain; no BWS proxy boundary | Not adopted                               |

## Related Policies

- [Windlass security policy](../../SECURITY.md)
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
- [mise: Automatic tool updates](https://mise.jdx.dev/dev-tools/#automatic-tool-updates)
- [mise: Minimum release age](https://mise.jdx.dev/security.html#minimum-release-age)
- [mise: Configuration trust](https://mise.jdx.dev/security.html#configuration-trust)
- [npm CLI: `.npmrc` configuration](https://docs.npmjs.com/cli/v11/configuring-npm/npmrc)
- [Bitwarden: Developer quick start](https://bitwarden.com/help/developer-quick-start.md)
- [Bitwarden: Secrets Manager CLI](https://bitwarden.com/help/secrets-manager-cli.md)
- [Bitwarden: Machine accounts](https://bitwarden.com/help/machine-accounts/)
- [Bitwarden: Projects](https://bitwarden.com/help/projects/)
- [Bitwarden: Access tokens](https://bitwarden.com/help/access-tokens/)
- [Bitwarden: GitHub Actions integration](https://bitwarden.com/help/github-actions-integration.md)
- [Bitwarden: `sm-action` v3.0.1 README](https://github.com/bitwarden/sm-action/blob/v3.0.1/README.md)
