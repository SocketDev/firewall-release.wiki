# Socket Firewall Configuration

Socket Firewall Enterprise can be configured through environment variables or configuration files. Configuration applies to both [Wrapper Mode](Wrapper-Mode) and [Service Mode](Service-Setup).

## Configuration Files

By default, the proxy loads configuration from `.sfw.config` in your home directory and `/run/secrets/dot-env-secrets` (designed for use with Docker).

If the `SFW_CONFIG_RELATIVE_PATHS` environment variable is set, Socket Firewall will load configuration from multiple sources in order:

1. `.sfw.config` (current directory)
2. `.sfw.config` (parent directories)  
3. `.sfw.config` (home directory)
4. `/run/secrets/dot-env-secrets`

Configuration files use dotenv format:
```bash
SOCKET_API_TOKEN=sktsec_your_api_token_here_api
SFW_HOSTNAME=your.proxy.hostname
```

## Configuration Options

<table>
  <thead>
    <tr>
      <th>Configuration Variable</th>
      <th>Valid Modes</th>
      <th>Is Required</th>
      <th>Instructions</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>SOCKET_API_TOKEN</code></td>
      <td>✅ Service Mode<br>✅ Wrapper Mode</td>
      <td>Yes</td>
      <td>
        Socket API token with required scopes: <code>packages</code>, <code>entitlements:list</code>.<br><br>
        Get your API token from <a href="https://socket.dev">socket.dev</a>.<br><br>
        <strong>Example:</strong><br>
        <code>export SOCKET_API_TOKEN=sktsec_your_api_token_here_api</code><br><br>
        <strong>Legacy aliases:</strong> The names below are accepted for back-compat. <code>SOCKET_API_TOKEN</code> wins if multiple are set; otherwise the first one in this order wins:
        <ul>
          <li><code>SOCKET_API_KEY</code> (firewall's previous canonical name)</li>
          <li><code>SOCKET_CLI_API_TOKEN</code></li>
          <li><code>SOCKET_CLI_API_KEY</code></li>
          <li><code>SOCKET_SECURITY_API_TOKEN</code></li>
          <li><code>SOCKET_SECURITY_API_KEY</code></li>
        </ul>
      </td>
    </tr>
    <tr>
      <td><code>SFW_CONFIG_RELATIVE_PATHS</code></td>
      <td>✅ Service Mode<br>✅ Wrapper Mode</td>
      <td>No</td>
      <td>
        Determines whether Firewall config will be loaded from paths relative to the current working directory. This is particularly useful if you're running in CLI wrapper mode and want to use different configurations for different local projects.<br><br>
        <strong>Example:</strong><br>
        <code>export SFW_CONFIG_RELATIVE_PATHS=true</code>
      </td>
    </tr>
    <tr>
      <td><code>SFW_HOSTNAME</code></td>
      <td>✅ Service Mode<br>❌ Wrapper Mode</td>
      <td>Yes (service mode)</td>
      <td>
        The hostname which will be used to address the proxy server.<br><br>
        <strong>Example:</strong><br>
        <code>export SFW_HOSTNAME=your.proxy.hostname</code>
      </td>
    </tr>
    <tr>
      <td><code>SFW_CA_CERT_PATH</code></td>
      <td>✅ Service Mode<br>❌ Wrapper Mode</td>
      <td>Yes (service mode)</td>
      <td>
        Path to a PEM-encoded CA certificate file. See <a href="Generating-Keys">Generating Keys</a> for instructions.<br><br>
        <strong>Example:</strong><br>
        <code>export SFW_CA_CERT_PATH=/path/to/ca.crt</code>
      </td>
    </tr>
    <tr>
      <td><code>SFW_CA_KEY_PATH</code></td>
      <td>✅ Service Mode<br>❌ Wrapper Mode</td>
      <td>Yes (service mode)</td>
      <td>
        Path to a PEM-encoded CA key file. See <a href="Generating-Keys">Generating Keys</a> for instructions.<br><br>
        <strong>Example:</strong><br>
        <code>export SFW_CA_KEY_PATH=/path/to/ca.key</code>
      </td>
    </tr>
    <tr>
      <td><code>SFW_HTTP_PORT</code></td>
      <td>✅ Service Mode<br>✅ Wrapper Mode</td>
      <td>No</td>
      <td>
        Port on which to listen for HTTP CONNECT requests. Defaults to <code>80</code>.<br><br>
        <strong>Example:</strong><br>
        <code>export SFW_HTTP_PORT=8080</code>
      </td>
    </tr>
    <tr>
      <td><code>SFW_HTTPS_PORT</code></td>
      <td>✅ Service Mode<br>✅ Wrapper Mode</td>
      <td>No</td>
      <td>
        Port on which to listen for HTTPS CONNECT requests. Defaults to <code>443</code>.<br><br>
        <strong>Example:</strong><br>
        <code>export SFW_HTTPS_PORT=8443</code>
      </td>
    </tr>
    <tr>
      <td><code>SFW_BIND_ADDR</code></td>
      <td>✅ Service Mode<br>❌ Wrapper Mode</td>
      <td>No</td>
      <td>
        IP address or hostname the proxy server binds to. When unset, the server binds to all interfaces. Set to <code>127.0.0.1</code> to restrict the proxy to loopback-only access.<br><br>
        <strong>Example:</strong><br>
        <code>export SFW_BIND_ADDR=127.0.0.1</code>
      </td>
    </tr>
    <tr>
      <td><code>SFW_ALLOW_BAD_DESTINATION_CERT</code></td>
      <td>✅ Service Mode<br>✅ Wrapper Mode</td>
      <td>No</td>
      <td>
        Will ignore SSL errors when connecting to destination hosts. Must be set to the string <code>true</code> for the option to take effect.<br><br>
        <strong>Warning:</strong> Only use this option if you understand the security implications.<br><br>
        <strong>Example:</strong><br>
        <code>export SFW_ALLOW_BAD_DESTINATION_CERT=true</code>
      </td>
    </tr>
    <tr>
      <td><code>SFW_CUSTOM_REGISTRIES</code></td>
      <td>✅ Service Mode<br>✅ Wrapper Mode</td>
      <td>No</td>
      <td>
        A comma-delimited set of custom registry entries. See <a href="#custom-registries">Custom Registries</a> below for details.<br><br>
        <strong>Example:</strong><br>
        <code>export SFW_CUSTOM_REGISTRIES='npm:packages.example.com/npm-mirror,pypi:packages.example.com/pypi-mirror'</code>
      </td>
    </tr>
    <tr>
      <td><code>SFW_UNKNOWN_HOST_ACTION</code></td>
      <td>✅ Service Mode<br>✅ Wrapper Mode</td>
      <td>No</td>
      <td>
        Action to take when encountering unknown hosts. Valid values: <code>block</code>, <code>warn</code>, <code>ignore</code>. Defaults to <code>block</code>.<br><br>
        <strong>Example:</strong><br>
        <code>export SFW_UNKNOWN_HOST_ACTION=warn</code>
      </td>
    </tr>
    <tr>
      <td><code>SFW_JSON_REPORT_PATH</code></td>
      <td>✅ Service Mode<br>✅ Wrapper Mode</td>
      <td>No</td>
      <td>
        Path to write a JSON report of blocked packages.<br><br>
        <strong>Example:</strong><br>
        <code>export SFW_JSON_REPORT_PATH=/path/to/report.json</code>
      </td>
    </tr>
    <tr>
      <td><code>SFW_REPORT_MESSAGE</code></td>
      <td>✅ Service Mode<br>✅ Wrapper Mode</td>
      <td>No</td>
      <td>
        Custom message to display in the report when packages are blocked. Useful for linking to internal documentation (Wiki, Confluence) or providing organization-specific guidance. The message is displayed exactly as provided in the "Need help?" section of the report.<br><br>
        <strong>Example:</strong><br>
        <code>export SFW_REPORT_MESSAGE="For internal guidance, see https://wiki.example.com/security/sfw"</code>
      </td>
    </tr>
    <tr>
      <td><code>SFW_DEBUG</code></td>
      <td>✅ Service Mode<br>✅ Wrapper Mode</td>
      <td>No</td>
      <td>
        Enable debug logging. Must be set to the string <code>true</code> to enable.<br><br>
        <strong>Example:</strong><br>
        <code>export SFW_DEBUG=true</code>
      </td>
    </tr>
    <tr>
      <td><code>SFW_WINDOWS_RESOLVE_TIMEOUT_MS</code></td>
      <td>❌ Service Mode<br>✅ Wrapper Mode</td>
      <td>No</td>
      <td>
        Windows only. Timeout in milliseconds for the <code>powershell.exe</code> fallback used to resolve the wrapped command when it cannot be found on <code>PATH</code>/<code>PATHEXT</code> directly. Defaults to <code>10000</code>. Raise it on runners where PowerShell start-up is slow, such as Windows ARM under emulation. Non-numeric or non-positive values are ignored.<br><br>
        <strong>Example:</strong><br>
        <code>export SFW_WINDOWS_RESOLVE_TIMEOUT_MS=30000</code>
      </td>
    </tr>
    <tr>
      <td><code>SFW_TELEMETRY_ENDPOINT</code></td>
      <td>✅ Service Mode<br>✅ Wrapper Mode</td>
      <td>No</td>
      <td>
        Custom URL endpoint for telemetry data. Must be a valid URL. Defaults to <code>https://api.socket.dev/v0/telemetry</code>.<br><br>
        <strong>Example:</strong><br>
        <code>export SFW_TELEMETRY_ENDPOINT=https://custom.telemetry.endpoint/v0/telemetry</code>
      </td>
    </tr>
    <tr>
      <td><code>SFW_UPSTREAM_PROXY</code></td>
      <td>✅ Service Mode<br>❌ Wrapper Mode</td>
      <td>No</td>
      <td>
        HTTP proxy URL to route all outbound traffic through. Supports Basic authentication via credentials in the URL.<br><br>
        All outbound HTTP/HTTPS requests and raw TCP/TLS connections will be tunneled through this proxy. This includes Socket API calls, package registry requests, and any other network traffic initiated by the firewall.<br><br>
        <strong>Examples:</strong><br>
        <code>export SFW_UPSTREAM_PROXY=http://proxy.example.com:3128</code><br>
        <code>export SFW_UPSTREAM_PROXY=http://username:password@proxy.example.com:3128</code><br><br>
        <strong>Important:</strong> The firewall will verify that the proxy is reachable at startup. If the proxy is unreachable, the firewall will fail to start with an error.\<br><br>
        While this configuration option may be accepted by the CLI wrapper mode, it is not a tested workflow. If you need outbound proxy support for Firewall running in CLI wrapper mode, reach out to Socket support.
      </td>
    </tr>
    <tr>
      <td><code>SFW_SHARED_CACHE_HOST</code></td>
      <td>✅ Service Mode<br>❌ Wrapper Mode</td>
      <td>No</td>
      <td>
        Hostname for a shared Valkey/Redis cache. When configured, multiple firewall instances can share cached package check results, reducing API calls and improving performance in distributed deployments.<br><br>
        <strong>Example:</strong><br>
        <code>export SFW_SHARED_CACHE_HOST=valkey.example.com</code>
      </td>
    </tr>
    <tr>
      <td><code>SFW_SHARED_CACHE_PORT</code></td>
      <td>✅ Service Mode<br>❌ Wrapper Mode</td>
      <td>No</td>
      <td>
        Port for the shared Valkey/Redis cache. Defaults to <code>6379</code>.<br><br>
        <strong>Example:</strong><br>
        <code>export SFW_SHARED_CACHE_PORT=6379</code>
      </td>
    </tr>
    <tr>
      <td><code>SFW_SHARED_CACHE_PASSWORD</code></td>
      <td>✅ Service Mode<br>❌ Wrapper Mode</td>
      <td>No</td>
      <td>
        Password for authenticating with the shared Valkey/Redis cache.<br><br>
        <strong>Example:</strong><br>
        <code>export SFW_SHARED_CACHE_PASSWORD=your_cache_password</code>
      </td>
    </tr>
    <tr>
      <td><code>SFW_VERBOSE</code></td>
      <td>❌ Service Mode<br>✅ Wrapper Mode</td>
      <td>No</td>
      <td>
        Enables extra diagnostic output such as the "Protected by Socket Firewall" banner and package counts when no issues are detected. By default, the firewall only produces output when a request is blocked or an error occurs. Must be set to the string <code>true</code> to enable. Can also be set via the <code>--verbose</code> CLI flag.<br><br>
        <strong>Example:</strong><br>
        <code>export SFW_VERBOSE=true</code>
      </td>
    </tr>
    <tr>
      <td><code>SFW_STALE_WHILE_REVALIDATE_TTL_MS</code></td>
      <td>✅ Service Mode<br>❌ Wrapper Mode</td>
      <td>No</td>
      <td>
        Time in milliseconds after which cached package check results are considered stale for performance optimization. Stale entries are returned immediately while a background refresh is triggered. Defaults to <code>600000</code> (10 minutes).<br><br>
        <strong>Example:</strong><br>
        <code>export SFW_STALE_WHILE_REVALIDATE_TTL_MS=300000</code>
      </td>
    </tr>
    <tr>
      <td><code>SFW_STALE_IF_ERROR_TTL_MS</code></td>
      <td>✅ Service Mode<br>❌ Wrapper Mode</td>
      <td>No</td>
      <td>
        Time in milliseconds that cached package check results remain usable as a fallback when the Socket API is unavailable. Entries within this TTL are returned when API calls fail. Defaults to <code>86400000</code> (24 hours).<br><br>
        <strong>Example:</strong><br>
        <code>export SFW_STALE_IF_ERROR_TTL_MS=43200000</code>
      </td>
    </tr>
  </tbody>
</table>

## Custom Registries

Socket Firewall can filter traffic for custom registries. Each entry must take the form `kind:fqdn`, `kind:fqdn/url-prefix`, `kind:protocol://fqdn`, or `kind:protocol://fqdn/url-prefix`.

> 💡 **Tip:** Do not include the trailing slash (`/`) when setting custom registries.

### Valid Registry Kinds

These inspect requests and enforce security policies for the corresponding ecosystem:

- `npm` - npm registry
- `pypi` - Python Package Index
- `maven` - Maven repository
- `golang` - Go modules proxy
- `gem` - RubyGems registry
- `cargo` - Rust crates registry
- `nuget` - NuGet package registry

#### Special Kinds

- `block` - All traffic to the specified host will be blocked
- `wrap` - TLS is terminated and re-encrypted by the proxy, but no package-level inspection is performed. The client must trust the Socket Firewall CA certificate. Use this for hosts that need to pass through the proxy and whose clients support custom CA configuration.
- `bypass` - Traffic is forwarded directly to the destination without any TLS interception. The client sees the original destination certificate, not one signed by the Socket Firewall CA. Use this for clients that respect `HTTP_PROXY` but do not support custom CA certificates (e.g., `git` in some cases).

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

### Protocol Override (Optional)

By default, Socket Firewall determines whether to use HTTP or HTTPS based on the destination TCP port. However, you can explicitly specify the protocol by including it as a URL scheme:

```bash
# Force HTTPS even if connecting on a non-standard port
export SFW_CUSTOM_REGISTRIES='npm:https://packages.example.com:8080'

# Force HTTP
export SFW_CUSTOM_REGISTRIES='npm:http://packages.example.com:3000'

# Can be combined with URL prefix
export SFW_CUSTOM_REGISTRIES='npm:https://packages.example.com/npm-mirror'

# Without protocol (uses port-based detection)
export SFW_CUSTOM_REGISTRIES='npm:packages.example.com'
```

This is useful when your custom registry uses non-standard ports or when you need to override the port-based protocol detection.

### Multiple Custom Registries

Multiple prefixed registry entries are allowed. For example, the following configuration is valid:

```bash
export SFW_CUSTOM_REGISTRIES='npm:packages.example.com/npm-mirror,pypi:packages.example.com/pypi-mirror'
```

### Overriding a Default Registry

Socket Firewall ships with a built-in registry table covering the public registries of the supported ecosystems, so those hosts need no configuration. A custom entry whose FQDN matches a built-in registry **replaces** the built-in entry, so `SFW_CUSTOM_REGISTRIES` is also how you change the disposition of a default registry — `block:rubygems.org` to keep builds off it, or `wrap:rubygems.org` to let its traffic through without package inspection.

> **Tip:** Overriding an inspected registry to `wrap` or `bypass` turns off package inspection for everything that host serves: its packages are no longer checked against your policy while the override is in place. Prefer keeping the ecosystem kind, and treat such overrides as temporary.
