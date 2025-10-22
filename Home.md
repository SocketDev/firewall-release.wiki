# Socket Firewall Documentation

Socket Firewall is an HTTP/HTTPS proxy server that intercepts package manager requests and enforces security policies by blocking dangerous packages. It supports npm, PyPI, Maven, Go modules, RubyGems, Cargo, and NuGet registries.

<table>
  <tr>
  <td><img alt="Socket logo" src="./socket-square.svg" width="100" height="100"></td>
  <td><b>Experimental:</b> This software is in beta and still undergoing regular changes. Additionally, use of this software requires a paid license; please contact Socket sales if you're interested in evaluating Socket Firewall.</td>
  </tr>
</table>

## Support Matrix

| Ecosystem             | Package Manager | Wrapper Mode               | Service Mode - HTTP | Service Mode - HTTPS |
| --------------------- | --------------- | -------------------------- | ------------------- | -------------------- |
| JavaScript/TypeScript | npm             | :white_check_mark:         | :white_check_mark:  | :white_check_mark:   |
| JavaScript/TypeScript | yarn            | :white_check_mark:         | :white_check_mark:  | :white_check_mark:   |
| JavaScript/TypeScript | pnpm            | :white_check_mark:         | :white_check_mark:  | :white_check_mark:   |
| Python                | uv              | :white_check_mark:         | :white_check_mark:  | :white_check_mark:   |
| Python                | pip             | :white_check_mark:         | :white_check_mark:  | :white_check_mark:   |
| Python                | Poetry          | :x: (1)                    | :x: (1)             | :x: (1)              |
| Rust                  | Cargo           | :white_check_mark:         | :white_check_mark:  | :x: (2)              |
| Go                    | Go Modules      | :large_orange_diamond: (3) | :white_check_mark:  | :white_check_mark:   |
| Java/Scala/Kotlin     | Maven           | :x: (4)                    | :white_check_mark:  | :x: (5)              |
| Java/Scala/Kotlin     | Gradle          | :x: (4)                    | :white_check_mark:  | :x: (5)              |
| Ruby                  | gem             | :white_check_mark:         | :white_check_mark:  | :x: (6)              |
| Ruby                  | Bundler         | :white_check_mark:         | :white_check_mark:  | :x: (6)              |
| .NET                  | NuGet           | :white_check_mark:         | :white_check_mark:  | :white_check_mark:   |

## Downloads

Download the latest `sfw` binaries from the [releases page](https://github.com/SocketDev/firewall-release/releases). We provide builds for:
- Linux (Intel/AMD)
- macOS (Intel)
- macOS (Apple Silicon)
- Windows

## Setup and Usage Guides

- [Wrapper Mode](Wrapper-Mode) - Run package manager commands through the proxy with automatic configuration
- Server and Client Setup
  - [Generating Keys](Generating-Keys) - Generate CA certificate and private key for service mode
  - [Service Setup](Service-Setup) - Run Socket Firewall as a persistent service
  - [Client Setup](Client-Setup) - Configure clients to use the Socket Firewall proxy
- [Configuration](Configuration) - Detailed configuration options for all modes

## Footnotes

1. Poetry has issues utilizing a proxy for package management requests. Poetry is not supported at this time.
2. Cargo has trouble interacting with a TLS-encrypted proxy. Traffic sent to and received by the remote registry will be encrypted, but initial per-request Socket Firewall config may be sent unencrypted. We recommend Cargo users to use the CLI wrapper or an on-prem HTTP service instance.
3. Wrapper mode is supported for Golang in Linux. However, due to how Golang interacts with system certificates and the keychain on MacOS, wrapper mode is not currently supported.
4. Unfortunately, Maven and Gradle require manual editing of configuration files in order to configure a proxy. For that reason, they are unsupported by `sfw` running in wrapper mode.
5. Maven and Gradle rely on a HTTP library that does not support TLS for HTTP proxy connections (the Socket Firewall URL). However, HTTPS to the destination is supported. It is recommended to configure this for on-prem, where per-request Socket Firewall configuration can be sent unencrypted in the initial CONNECT without security concerns.
6. Maven and Gradle rely on a HTTP library that does not support TLS for HTTP proxy connections (the Socket Firewall URL). However, HTTPS to the destination is supported. It is recommended to that Ruby users should interact with Socket Firewall through the CLI wrapper or via an on-prem service instance.
