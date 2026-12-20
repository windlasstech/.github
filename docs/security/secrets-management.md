# Secrets Management

> [!NOTE]  
> This page is part of the Windlass organization security policy. Start with
> [SECURITY.md](../../SECURITY.md).

Windlass uses Bitwarden Secrets Manager (BWS) for local development and for selected secrets shared
between local machines and CI. This page is the canonical policy for local secret handling and CI
secret storage and access boundaries.

## Scope

This policy covers developer machines and the trusted commands that run on them, together with CI
and service storage and access boundaries. For local development, retrieve all downstream secrets,
such as package registry tokens, from BWS. By default, direnv loads the required values into your
shell when you enter a trusted project and unloads them when you leave.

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
Never reuse or copy a local developer's BWS token into CI. The local token bootstrap and shell
handling guidance in [Bootstrap Authentication](#bootstrap-authentication) and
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
them. The bootstrap flow in [Fallback interactive bootstrap](#fallback-interactive-bootstrap) is the
sole exception to the manual-assignment prohibition: a non-echoing prompt reads the token and
exports it only for that recovery shell before you unset it. The exception does not permit literal
values in files, command arguments, or shell history.

Keep only secret IDs and reviewed lookup code in `.envrc`. Automatic retrieval from BWS by direnv is
not manual secret assignment. `.env.example` may list required variable names without values. Do not
generate real `.env` files. Applications must read the process environment. If the application loads
dotenv files, verify its merge order and precedence so a file cannot override the injected values.

## Bootstrap Authentication

### Provision the OS store once

`BWS_ACCESS_TOKEN` is the per-device machine-account bootstrap token that authenticates the CLI, not
a downstream secret. Obtain it through the organization-approved protected bootstrap store and
process. Configure the local BWS CLI for Windlass's Bitwarden EU service. Enroll the token once per
device using the command for your OS. Use a separate BWS machine account and token for each device.
The shared service name `com.windlasstech.bws` is only a local lookup key; it does not mean devices
share a token.

**macOS Keychain:** Run this one-time enrollment command in a terminal:

```sh
security add-generic-password -a "$USER" -s "com.windlasstech.bws" -l "Windlass BWS Access Token" -w
```

Keep `-w` last so `security` securely prompts for the token. Never put the token in a command
argument. Do not add `-U` except when intentionally rotating the item. For subsequent lookups,
`$USER` must match the account used at enrollment.

**GNU/Linux Secret Service:** Use `secret-tool` (`libsecret-tools` on Debian, `libsecret` on
Fedora/RHEL) with an accessible, unlocked Secret Service. On other distributions, install the
package that provides `/usr/bin/secret-tool`. Run this command in a terminal and enter the token at
the hidden TTY prompt:

```sh
secret-tool store --label="Windlass BWS Access Token" service com.windlasstech.bws
```

Either store may ask you to unlock it or approve access. A headless or SSH session may not have
access to the store or its approval prompt.

### Install the process-scoped executable

direnv runs `.envrc` in a Bash subshell, even when your interactive shell is Zsh. Functions from
your interactive shell profile are not available there. Instead, run `mkdir -p ~/.local/bin`, save
exactly one of the scripts below as `~/.local/bin/bws-secure`, and run
`chmod 700 ~/.local/bin/bws-secure`. Use a trusted `PATH` and keep xtrace (`set -x`) and automatic
export (`set -a`) off. Start without pre-exported `BWS_ACCESS_TOKEN`, `bws_token`, or `NPM_TOKEN`.

**macOS (Zsh):**

```zsh
#!/bin/zsh
if [[ -o xtrace ]]; then
  printf 'bws-secure: disable xtrace before use\n' >&2
  exit 1
fi
bws_token="$(security find-generic-password -a "$USER" -s "com.windlasstech.bws" -w)" || exit $?
[[ -n $bws_token ]] || exit 1
BWS_ACCESS_TOKEN="$bws_token" exec bws "$@"
```

**GNU/Linux (Bash):**

```bash
#!/bin/bash
if [[ -o xtrace ]]; then
  printf 'bws-secure: disable xtrace before use\n' >&2
  exit 1
fi
bws_token="$(secret-tool lookup service com.windlasstech.bws)" || exit $?
[[ -n $bws_token ]] || exit 1
BWS_ACCESS_TOKEN="$bws_token" exec bws "$@"
```

The script refuses to run when xtrace is active. If the lookup fails or returns an empty token, it
exits before starting `bws`. Otherwise, `exec` replaces the script with `bws`, so the caller
receives the `bws` exit status. The retrieved token passes from script memory to the `bws` process
environment, not to the parent shell, command arguments, history, or files. Limiting scope does not
erase memory.

### Enable direnv in your shell once

Install `direnv`, `bws`, and `jq`. Add the lines for your shell to the end of its profile, then open
a new interactive shell. The `PATH` must resolve all three tools and `bws-secure` to trusted
executables.

**macOS (`~/.zshrc`):**

```zsh
export PATH="$HOME/.local/bin:$PATH"
eval "$(direnv hook zsh)"
```

**GNU/Linux (`~/.bashrc`):**

```bash
export PATH="$HOME/.local/bin:$PATH"
eval "$(direnv hook bash)"
```

Use `eval` only for these official direnv hooks, never for secret retrieval. Do not put helper
functions or tokens in either profile.

### Fallback interactive bootstrap

Use this prompt only for recovery or when no usable OS store or session exists. Do not use it for
routine development or downstream secrets. In a trusted interactive terminal, run the command for
your shell, then the shared commands below. Enter the bootstrap token only at the non-echoing
`BWS access token:` prompt.

**Bash:**

```bash
read -r -s -p "BWS access token: " BWS_ACCESS_TOKEN
```

**Zsh (macOS default):**

```zsh
read -rs 'BWS_ACCESS_TOKEN?BWS access token: '
```

In Zsh, the `name?prompt` form displays the prompt only in an interactive shell. In either shell,
restore the output newline and export the token for the recovery work:

```sh
printf '\n'
export BWS_ACCESS_TOKEN
```

For recovery only, use `bws run` in place of `bws-secure run` in
[One-off process-scoped execution](#one-off-process-scoped-execution). Keep the quoted command and
`/usr/bin/env -u` wrapper unchanged. The parent shell retains the exported token, so other commands
started from it can inherit the token. Run `unset BWS_ACCESS_TOKEN` as soon as the recovery work is
done.

## Machine Accounts and Project Access

Use a purpose-specific machine account for each developer/device or workload. Grant it access only
to the projects it needs. Use read-only access by default; reserve read/write access for approved
administration. Activity under a shared machine account does not identify an individual developer.

## Inject Secrets for Local Commands

Use a reviewed `.envrc` in the project root. Replace `<SECRET_ID>` with the UUID of the project's
approved npm token, not its value. Start without an exported `NPM_TOKEN` so npm cannot fall back to
an inherited, stale token.

```bash
set -euo pipefail

NPM_TOKEN_SECRET_ID="<SECRET_ID>"
NPM_TOKEN="$(bws-secure secret get "$NPM_TOKEN_SECRET_ID" | jq -er '.value | strings | select(length > 0)')"
export NPM_TOKEN
```

The `jq` filter requires a nonempty string: a missing, null, non-string, or empty `.value` fails the
lookup. `pipefail` catches failure from either `bws-secure` or `jq`. Assigning before exporting
preserves the pipeline status, so `set -e` aborts loading on failure. Only `NPM_TOKEN` is exported,
never `BWS_ACCESS_TOKEN`. Never print the JSON or token.

1. Review the entire `.envrc` and any code it calls. From the project root, run `direnv allow` once
   for that revision. Review and approve again after changes. Never source `.envrc` manually.
2. For daily work, `cd` into the project and wait for direnv to load successfully at the prompt. If
   loading fails, stop before running npm. Otherwise, run ordinary commands such as `npm install`
   and `npm run dev`. direnv is not a sandbox: every command you start there, including npm
   lifecycle scripts, can read the token. Run only trusted code.
3. When you `cd` outside the project tree, the shell hook unloads `NPM_TOKEN` at the next prompt.
   Already-running child processes retain their copies.

For credentials in `.npmrc`, Windlass permits only environment-variable references, never literal
tokens. This is a syntax template, not a usable endpoint:

```ini
//<APPROVED_REGISTRY_SCOPE>:_authToken=${NPM_TOKEN}
```

Replace `<APPROVED_REGISTRY_SCOPE>` with the approved registry host and any required path from the
applicable setup guide. Never substitute a public registry host unless organization policy
explicitly approves sending the token with that request. For Secure Registry, use the Secure
Registry Setup Guide and [Dependency Security](./dependency-security.md#secure-registry) for the
exact scope, registry URL, and authentication mapping. Do not infer them from this template.

npm substitutes environment variables when it reads `.npmrc`. By default, it leaves a reference
unchanged if the variable is unset. After direnv loads successfully, npm expands the injected
`NPM_TOKEN` directly; no wrapper or manual export is needed. Other clients must support equivalent
indirection; never substitute a literal token in the configuration.

### One-off process-scoped execution

Use `bws-secure run` only when one command needs secrets without loading them into your shell. This
is not the daily default. Start in a trusted shell without downstream credentials already exported.
Replace `<PROJECT_ID>` with a BWS project containing only the secrets the command needs, including
one named `NPM_TOKEN`. Review all secret names: they become environment variable names and can
change shell or tool behavior.

```sh
bws-secure run --project-id "<PROJECT_ID>" -- '/usr/bin/env -u BWS_ACCESS_TOKEN npm run dev'
bws-secure run --project-id "<PROJECT_ID>" -- '/usr/bin/env -u BWS_ACCESS_TOKEN npm install'
```

Keep the command after `--` in one quoted string. BWS runs it through a command shell that can read
the bootstrap token before `/usr/bin/env` starts. Use a trusted command shell and `PATH`: the
absolute path selects `env`, but `env` finds npm through `PATH`. The `-u` removes only
`BWS_ACCESS_TOKEN` before npm and its lifecycle scripts start. Project secrets, `HOME`, and any
unrelated exported credentials remain available to them.

## Retrieve a Single Secret

For project use, retrieve the value in the reviewed `.envrc`. For one-off process isolation, use
`bws-secure run`. A trusted integration that needs one value may use `bws-secure secret get` and
consume the returned JSON's `.value` field in memory without displaying the response or the value.

The JSON from both `bws secret list` and `bws secret get` includes secret values. Do not use these
commands for casual inspection, log their output, or redirect it to a file.

## Create or Update Secrets

The documented CLI create and edit forms accept secret values as command-line arguments. Do not put
literal values into interactive commands. Administrators must use the Bitwarden web UI or an
approved SDK or administrative workflow that keeps values out of command arguments and logs.

## Token Lifecycle and CLI State

Bitwarden shows an access token only once; it cannot be retrieved later. Its default expiry is
**Never**. Windlass requires a bounded expiry wherever operationally feasible and planned rotation
for every token. When rotating a local token, update the existing OS-store item through the same
[secure provisioning flow](#provision-the-os-store-once). Do not leave old values in shell profiles
or files.

Revoke affected tokens on compromise or offboarding. Existing authenticated sessions may continue
for up to one hour after revocation, and encrypted CLI state files may preserve access until session
expiry. Assess which downstream credentials were exposed and rotate them when the incident scope
requires it.

## Related Policies

- [Windlass security policy](../../SECURITY.md)
- [Secure Registry](./dependency-security.md#secure-registry)
- [Secure Registry in GitHub Actions](./workflow-hardening.md#secure-registry-in-github-actions)

## References

- Apple `security(1)`: run `man security` on macOS.
- [direnv hook documentation](https://github.com/direnv/direnv/blob/master/docs/hook.md)
- [GNOME libsecret secret-tool implementation](https://github.com/GNOME/libsecret/blob/main/tool/secret-tool.c)
- [Bitwarden: Developer quick start](https://bitwarden.com/help/developer-quick-start.md)
- [Bitwarden: Secrets Manager CLI](https://bitwarden.com/help/secrets-manager-cli.md)
- [Bitwarden: Machine accounts](https://bitwarden.com/help/machine-accounts/)
- [Bitwarden: Projects](https://bitwarden.com/help/projects/)
- [Bitwarden: Access tokens](https://bitwarden.com/help/access-tokens/)
- [Bitwarden: GitHub Actions integration](https://bitwarden.com/help/github-actions-integration.md)
- [Bitwarden: `sm-action` v3.0.1 README](https://github.com/bitwarden/sm-action/blob/v3.0.1/README.md)
- [npm CLI: npmrc configuration](https://github.com/npm/cli/blob/latest/docs/lib/content/configuring-npm/npmrc.md)
