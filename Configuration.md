# Socket Firewall Configuration

Socket Firewall Enterprise can be configured through environment variables or configuration files. Configuration applies to both [Wrapper Mode](Wrapper-Mode) and [Service Mode](Service-Setup).

## Configuration Files

The proxy loads configuration from multiple sources in order:
1. `.sfw.config` (current directory)
2. `.sfw.config` (parent directories)  
3. `.sfw.config` (home directory)
4. `/run/secrets/dot-env-secrets` (Docker secrets)

Configuration files use dotenv format:
```bash
SOCKET_API_KEY=sktsec_your_api_key_here_api
SFW_HOSTNAME=your.proxy.hostname
```

## Configuration Options

### Required Options

#### `SOCKET_API_KEY` (string)

Socket API token with required scopes: `packages`, `entitlements:list`.

Get your API key from [socket.dev](https://socket.dev).

```bash
export SOCKET_API_KEY=sktsec_your_api_key_here_api
```

### Service Mode Required Options

The following options are required *only* when running in service mode (`sfw --service`); they are not needed and should not be set when running wrapper mode:

#### `SFW_HOSTNAME` (string)

The hostname which will be used to address the proxy server.

```bash
export SFW_HOSTNAME=your.proxy.hostname
```

#### `SFW_CA_CERT_PATH` (string)

Path to a PEM-encoded CA certificate file. See [Generating Keys](Generating-Keys) for instructions.

```bash
export SFW_CA_CERT_PATH=/path/to/ca.crt
```

#### `SFW_CA_KEY_PATH` (string)

Path to a PEM-encoded CA key file. See [Generating Keys](Generating-Keys) for instructions.

```bash
export SFW_CA_KEY_PATH=/path/to/ca.key
```

### Optional Options

#### `SFW_HTTP_PORT` (number)

Port on which to listen for HTTP CONNECT requests. Defaults to `80`.

```bash
export SFW_HTTP_PORT=8080
```

#### `SFW_HTTPS_PORT` (number)

Port on which to listen for HTTPS CONNECT requests. Defaults to `443`.

```bash
export SFW_HTTPS_PORT=8443
```

#### `SFW_ALLOW_BAD_DESTINATION_CERT` (boolean)

Will ignore SSL errors when connecting to destination hosts. Must be set to the string `true` for the option to take effect.

**Warning:** Only use this option if you understand the security implications.

```bash
export SFW_ALLOW_BAD_DESTINATION_CERT=true
```

#### `SFW_CUSTOM_REGISTRIES` (string)

A comma-delimited set of custom registry entries. See [Custom Registries](#custom-registries) below for details.

```bash
export SFW_CUSTOM_REGISTRIES='npm:packages.example.com/npm-mirror,pypi:packages.example.com/pypi-mirror'
```

#### `SFW_UNKNOWN_HOST_ACTION` (string)

Action to take when encountering unknown hosts. Valid values: `block`, `warn`, `ignore`. Defaults to `block`.

```bash
export SFW_UNKNOWN_HOST_ACTION=warn
```

#### `SFW_JSON_REPORT_PATH` (string)

Path to write a JSON report of blocked packages.

```bash
export SFW_JSON_REPORT_PATH=/path/to/report.json
```

#### `SFW_DEBUG` (boolean)

Enable debug logging. Must be set to the string `true` to enable.

```bash
export SFW_DEBUG=true
```

#### `SFW_TELEMETRY_DISABLED` (boolean)

Disables telemetry reporting to Socket. Must be set to the string `true` to disable.

```bash
export SFW_TELEMETRY_DISABLED=true
```

#### `SFW_TELEMETRY_ENDPOINT` (string)

Custom URL endpoint for telemetry data. Must be a valid URL. Defaults to `https://api.socket.dev/v0/telemetry`.

```bash
export SFW_TELEMETRY_ENDPOINT=https://custom.telemetry.endpoint/v0/telemetry
```

## Custom Registries

Socket Firewall can filter traffic for custom registries. Each entry must take the form `kind:fqdn` or `kind:fqdn/url-prefix`.

### Valid Registry Kinds

- `npm` - npm registry
- `pypi` - Python Package Index
- `maven` - Maven repository
- `golang` - Go modules proxy
- `gem` - RubyGems registry
- `cargo` - Rust crates registry
- `nuget` - NuGet package registry
- `block` - All traffic to the specified host will be blocked
- `wrap` - All traffic to the specified host will be blindly forwarded without inspecting requests

### FQDN Matching

The FQDN value should match the exact hostname that your package manager is configured to use.

### URL Prefix (Optional)

An optional URL prefix is allowed. Some private registry services support multiple types of package manager, determined by the first part of the path. For example, you might have an `.npmrc` file that looks something like this:

```
; The trailing slash is required
registry=https://packages.example.com/npm-mirror/

; Auth token scoped to the exact host + path prefix
always-auth=true
//packages.example.com/npm-mirror/:_authToken=${NPM_TOKEN}

; You've installed the Socket Firewall CA locally, so you can trust the proxied TLS connection
strict-ssl=true
```

If this were your npm configuration, the corresponding custom registry config would look like this:

```bash
export SFW_CUSTOM_REGISTRIES='npm:packages.example.com/npm-mirror'
```

When configured in this way, Socket Firewall will intercept traffic to `packages.example.com` in the same way it does for standard public registries.

### Multiple Custom Registries

Multiple prefixed registry entries are allowed. For example, the following configuration is valid:

```bash
export SFW_CUSTOM_REGISTRIES='npm:packages.example.com/npm-mirror,pypi:packages.example.com/pypi-mirror'
```
