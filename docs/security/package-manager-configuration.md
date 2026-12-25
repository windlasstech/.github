# Package Manager Configuration

> [!NOTE]
>
> This page is part of the Windlass organization security policy. Complete
> [Secrets Management: Bind Credentials to the Approved Device](./secrets-management.md#bind-credentials-to-the-approved-device)
> and review the
> [committed fnox configuration](./secrets-management.md#review-the-committed-configuration) before
> using these instructions.

Do not force Secure Registry selection through committed project configuration. External
contributors without the per-user configuration below use their normal public registries and need no
Windlass credentials. Authorized members configure registry routing and credential references in
trusted per-user locations. Remove any project-level setting that would independently select the
protected registry for credential-less contributors.

## Secure Registry endpoints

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

## Configure npm and Bun

Do not commit a project `.npmrc` for this integration. Authorized members configure the fixed Secure
Registry JavaScript endpoint and environment references in their per-user `~/.npmrc`:

```ini
registry=https://registry.stepsecurity.io/javascript
//registry.stepsecurity.io/javascript/:_authToken=${STEPSECURITY_REGISTRY_KEY}::dev:${STEPSEC_DEVICE_ID}
```

External contributors without that user file retain npm and Bun's default public registry. The
registry URL routes package resolution, and the auth scope alone does not route metadata or tarball
requests. At runtime, npm or Bun expands the raw key or generated proxy placeholder and appends the
device suffix. The clients then add the `Bearer` scheme automatically to the complete `_authToken`
value; do not add another scheme prefix in `.npmrc`. fnox substitutes only the placeholder substring
within the resulting header. Keep literal credentials out of every configuration layer.

An optional generator for the same user file is:

```sh
npm config set --location=user registry 'https://registry.stepsecurity.io/javascript'
npm config set --location=user //registry.stepsecurity.io/javascript/:_authToken '${STEPSECURITY_REGISTRY_KEY}::dev:${STEPSEC_DEVICE_ID}'
```

Use single quotes exactly as shown so the shell persists the credential placeholders rather than
expanding them. Do not use backslash-escaped placeholders or `--location=project`. If the generator
is used, run it with synthetic environment values and review the resulting file before use. Never
run the Setup Guide's raw-key `npm config set` form locally.

The fnox sandbox hides the default user `~/.npmrc`, so merge `sandbox_allow_read = ["~/.npmrc"]`
into the existing `[proxy]` table. If `NPM_CONFIG_USERCONFIG` or XDG configuration selects another
file, allow only that exact effective path. Keep the user file limited to the approved registry and
placeholders, with no unrelated credentials, and use mode `0600` or an equivalent user-only ACL.

Bun reuses this per-user `.npmrc`. Do not put the raw key, suffixed credential, or token placeholder
in `bunfig.toml`. For both npm and Bun, `if_missing = "error"` keeps registry-key resolution
fail-closed. Verify `STEPSEC_DEVICE_ID` separately before operational use because fnox does not
validate that external variable. Do not rely on a client's treatment of an unset placeholder, an
empty credential, or a fallback registry.

### Bun Security Scanner API

When a Bun project uses the [Security Scanner API](https://bun.com/docs/pm/security-scanner-api)
with an external scanning service, add every hostname the scanner needs to the existing `[proxy]`
table's `allow_domains` array. Strict egress otherwise refuses the scanner's HTTPS tunnel before the
API request. Use the scanner's official documentation to identify its hosts; do not broaden Secure
Registry credential rules to authorize unrelated destinations.

`allow_domains` permits HTTPS tunneling to the exact host without credential substitution. It has no
method or path restrictions and is separate from `[[proxy.rules]]`, which require a `secret` or
`lease` and define credential injection. Keep the registry's exact-host credential rule unchanged.

For `@socketsecurity/bun-security-scanner` using its public package-verdict API, merge this field
into the existing `[proxy]` table:

```toml
[proxy]
allow_domains = ["firewall-api.socket.dev"]
```

This permits the scanner's public API traffic without injecting `STEPSECURITY_REGISTRY_KEY` or
requiring a Socket token in free mode. Without the entry, the scanner fails with
`Proxy refused to open a tunnel: 403 Forbidden`. For another scanner, allow only its documented API
host rather than copying the Socket entry.

## Configure pnpm

Require a stable patched pnpm release: `>=10.34.2 <11.0.0` or `>=11.5.3`. Prereleases are not
permitted. These releases do not expand environment placeholders in repository-controlled registry
and credential settings. Do not create a project `.npmrc` for this integration or point
`NPM_CONFIG_USERCONFIG`, `PNPM_CONFIG_NPMRC_AUTH_FILE`, or another override at a repository file.
External contributors without pnpm's per-user configuration retain the default public registry.

Authorized members write the registry and the literal credential placeholder to pnpm's trusted user
auth file:

```sh
pnpm config set registry 'https://registry.stepsecurity.io/javascript'
pnpm config set //registry.stepsecurity.io/javascript/:_authToken '${STEPSECURITY_REGISTRY_KEY}::dev:${STEPSEC_DEVICE_ID}'
```

The default global location writes these settings to the user's `auth.ini`. Single quotes preserve
`${STEPSECURITY_REGISTRY_KEY}` and `${STEPSEC_DEVICE_ID}` even when those variables have values.
Never replace the auth argument with an expanded or resolved key. Do not add `--location=project`,
redirect the commands into a repository file, or use a repository path through a config override.

Locate the global config path with `pnpm config get globalconfig`; `auth.ini` is beside that file.
The official path rules use `XDG_CONFIG_HOME` when set and platform defaults otherwise. Do not
assume that `PNPM_CONFIG_HOME` relocates `auth.ini`. It must be a regular file outside the
repository, not a symlink or redirect into one. Keep unrelated credentials out of this placeholder
file. Keep the file and its parent directory owned by the authorized OS user and inaccessible to
group and other users. Use mode `0600` for the file and `0700` for its directory on POSIX systems,
or an equivalent user-only ACL elsewhere. Verify these properties after the write.

First run the commands with synthetic `STEPSECURITY_REGISTRY_KEY` and `STEPSEC_DEVICE_ID` values
populated. Inspect the file outside any secret-bearing fnox session and confirm that it contains the
approved registry and exactly `${STEPSECURITY_REGISTRY_KEY}::dev:${STEPSEC_DEVICE_ID}`, with no
expanded synthetic value.

The default fnox sandbox hides `~/.npmrc`, not every pnpm `auth.ini`. If reviewed sandbox rules hide
the pnpm file, unhide only its exact path. For example, merge this entry into the existing `[proxy]`
table for the default macOS location:

```toml
sandbox_allow_read = ["~/Library/Preferences/pnpm/auth.ini"]
```

Use `~/.config/pnpm/auth.ini` for the default Linux location or the exact effective override path.
Do not expose the whole pnpm configuration directory, `~/.npmrc`, fnox state, or other credential
files. Add narrow read-denial rules for neighboring credential files and verify that the sandboxed
client can read this specific placeholder file without gaining broader pnpm-config access. Apply the
Windows platform limits in
[Secrets Management](./secrets-management.md#local-threat-model-and-platform-limits) when sandboxing
is unavailable.

## Configure uv

Require uv `>=0.4.23` and use `UV_DEFAULT_INDEX` for the default index. `UV_INDEX_URL` is
deprecated. Use the exact tenant username from the authenticated Setup Guide with the fixed Secure
Registry PyPI endpoint `https://registry.stepsecurity.io/python`. The process value has this shape:

```text
UV_DEFAULT_INDEX=https://<tenant-username>:<raw-key>::<encoded-dev-id>@registry.stepsecurity.io/python
```

Apply the URL-userinfo encoding requirements in
[Dependency Security: Local Client Integration](./dependency-security.md#local-client-integration).
The encoded identifier includes the complete `dev:<device-id>` value, so the colon becomes `%3A`.
Encode the tenant username and raw-key components too when required by URL userinfo, but do not
encode the structural delimiters between username, password, and host.

URL userinfo is not a fnox proxy substitution target, so this integration is exec-only. Use a
reviewed adapter that reads `STEPSECURITY_REGISTRY_KEY` and `STEPSEC_DEVICE_ID`, constructs the
complete URL in memory, and exposes only `UV_DEFAULT_INDEX` to uv. It must unset the raw key before
launching uv where feasible and must not print or log the URL, place it in command arguments, or
write it to `uv.toml`, `pyproject.toml`, a shell profile, `.netrc`, or uv's credential store.
External contributors without the adapter retain PyPI and need no Windlass-specific index
configuration.

Run the reviewed adapter through the canonical exec boundary:

```sh
fnox --if-missing error exec --only STEPSECURITY_REGISTRY_KEY -- <reviewed-uv-exec-adapter>
```

For a project with a committed current lockfile, the adapter runs `uv sync --locked`. Do not treat
`--no-build` as a sandbox or general safety switch; use it only when the reviewed project intends to
disable source-distribution builds. Exec does not hide uv's cache or credential stores. Run only
trusted project code and include the effective `UV_CACHE_DIR` or default `~/.cache/uv` in the
synthetic-secret persistence check.

## Configure Go

Use the exact tenant username from the authenticated Setup Guide with the fixed Secure Registry Go
endpoint `https://registry.stepsecurity.io/go`. The process-scoped `GOPROXY` value has this shape:

```text
GOPROXY=https://<tenant-username>:<raw-key>::<encoded-dev-id>@registry.stepsecurity.io/go
```

Apply the same URL-userinfo encoding requirements as uv. Do not append a module path or a `direct`
fallback. Go adds module-specific protocol paths itself, and a direct fallback could bypass Secure
Registry.

This URL-userinfo integration is exec-only. The reviewed adapter constructs the complete URL in
memory and supplies only `GOPROXY` to the Go child. It must not print or log the URL, expose it in
command arguments, or write it to `.netrc`, a shell profile, or Go's per-user configuration. Never
use `go env -w` for this credential-bearing value. External contributors without the adapter retain
Go's default module proxy behavior and need no Windlass-specific configuration.

Use the canonical exec boundary:

```sh
fnox --if-missing error exec --only STEPSECURITY_REGISTRY_KEY -- <reviewed-go-exec-adapter>
```

The adapter runs `go mod download`. Leave `GOSUMDB` at its default and never set `GOSUMDB=off`.
Follow [Dependency Security: Go](./dependency-security.md#go) for the optional checksum-database
proxy setting and required `sum.golang.org` reachability. Do not add `GOPRIVATE`, `GONOPROXY`, or
`GONOSUMDB` for ordinary public-module proxying. Preserve and review any existing private-module
settings so they cannot bypass the intended proxy or checksum verification.

Exec does not hide Go's caches. Include the effective `GOMODCACHE` and `GOCACHE` in synthetic-secret
persistence checks, and keep environment and process diagnostics from recording the authenticated
`GOPROXY` value.

## Configure Cargo

Use the registry name `stepsecurity` and configure only nonsecret registry settings in the user's
`$CARGO_HOME/config.toml`, which defaults to `~/.cargo/config.toml`. Do not put the source
replacement in a project `.cargo/config.toml`: the more-specific project setting takes precedence
and would force Secure Registry for external contributors. External contributors without the user
configuration retain crates.io.

```toml
[registries.stepsecurity]
index = "sparse+https://registry.stepsecurity.io/rust/"
credential-provider = "cargo:token"

[source.crates-io]
replace-with = "stepsecurity"

[source.stepsecurity]
registry = "sparse+https://registry.stepsecurity.io/rust/"
```

The registry-scoped `credential-provider` selects Cargo's built-in token provider. Do not run
`cargo login`, create `credentials.toml`, or configure a literal token in either configuration file.
The source replacement covers crates.io registry dependencies, not arbitrary Git dependencies;
review those sources separately.

For the applicable reviewed fnox proxy rule, set Cargo's delivery variable while retaining the
canonical fnox secret and exact host restriction:

```toml
[[proxy.rules]]
secret = "STEPSECURITY_REGISTRY_KEY"
env = "CARGO_REGISTRIES_STEPSECURITY_TOKEN"
domain = "registry.stepsecurity.io"
header = "authorization"
methods = ["GET"]
```

Merge `sandbox_allow_read = ["~/.cargo/config.toml"]` into the existing `[proxy]` table so Cargo can
read the per-user configuration. Add `~/.cargo/registry` to the existing `sandbox_allow_write` array
for Cargo's registry cache. Add `~/.cargo/git` only when reviewed Git dependencies require it. Do
not expose the entire Cargo home or `credentials.toml`.

Cargo sends the token as a Bearer credential but does not append the Windlass device suffix itself.
The following command requires the preceding `env = "CARGO_REGISTRIES_STEPSECURITY_TOKEN"` setting.
The `export` only appends the suffix to the generated placeholder delivered under that name, never
to the raw key. Do not run it with a rule that leaves `env` at its `STEPSECURITY_REGISTRY_KEY`
default, because the Cargo variable would be unset. fnox replaces that literal placeholder in the
approved header while preserving the suffix. Fetch with the committed lockfile:

```sh
fnox --if-missing error proxy run --sandbox -- sh -c '
  export CARGO_REGISTRIES_STEPSECURITY_TOKEN="${CARGO_REGISTRIES_STEPSECURITY_TOKEN}::dev:${STEPSEC_DEVICE_ID}"
  exec cargo fetch --locked
'
```

The shell and Cargo receive only the placeholder and device ID. fnox substitutes the raw key in the
approved `authorization` header while preserving `::dev:<device-id>`. Verify both index and package
download requests, and do not broaden the rule for an observed redirect or download host without
separate review.

## References

- [fnox: Credential proxy](https://fnox.jdx.dev/guide/proxy.html)
- [fnox: Configuration reference](https://fnox.jdx.dev/reference/configuration.html)
- [npm CLI: `.npmrc` configuration](https://docs.npmjs.com/cli/v11/configuring-npm/npmrc)
- [Bun: `.npmrc`](https://bun.com/docs/pm/npmrc)
- [Bun: Security Scanner API](https://bun.com/docs/pm/security-scanner-api)
- [Socket: Bun scanner API reference](https://github.com/SocketDev/bun-security-scanner/blob/main/docs/api.md)
- [pnpm: Auth and registry settings](https://pnpm.io/npmrc)
- [pnpm: `pnpm config`](https://pnpm.io/cli/config)
- [uv: Environment variables](https://docs.astral.sh/uv/reference/environment/)
- [uv: HTTP authentication](https://docs.astral.sh/uv/concepts/authentication/http/)
- [Go: Private-proxy credentials](https://go.dev/ref/mod#passing-credentials-to-private-proxies)
- [Cargo: Configuration](https://doc.rust-lang.org/cargo/reference/config.html)
- [Cargo: Registry authentication](https://doc.rust-lang.org/cargo/reference/registry-authentication.html)
- [Cargo: `cargo fetch`](https://doc.rust-lang.org/cargo/commands/cargo-fetch.html)
- [StepSecurity: Secure Registry Setup Guide](https://docs.stepsecurity.io/packages/secure-registry/setup-guide)
