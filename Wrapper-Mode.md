# Socket Firewall Wrapper Mode

Socket Firewall's wrapper mode provides the simplest way to run package manager commands through the security proxy. In this mode, the CLI automatically handles proxy setup, certificate generation, environment configuration, and cleanup - requiring minimal configuration from the user.

## Installation

There is not currently a formal installation mechanism. Simply download the latest `sfw` binaries from the [releases page](https://github.com/SocketDev/firewall-release/releases), rename to `sfw` or `sfw.exe`, set as executable (on Linux/Mac), and place it somewhere in your PATH.

**Note:** Our application binaries are not currently signed. On MacOS, you may need to configure the OS to allow execution of `sfw`. You can accomplish like so:

```bash
xattr -dr com.apple.quarantine ./path/to/sfw
```

Once the `sfw` binaries are signed, this step will no longer be necessary.

## Basic Usage

Run any package manager command through the proxy:

```bash
# Basic usage
sfw npm install lodash
sfw pip install requests
```

The CLI automatically:

- Starts the proxy server
- Generates or uses existing CA certificates
- Sets appropriate environment variables for package managers
- Runs the specified command with proxy configuration
- Shuts down the proxy when the command completes

## Configuration

### API Token (Required)

The only required configuration is your Socket API token, which can be set in one of two ways:

#### Environment Variable
```bash
# Required scopes: packages, entitlements:list
export SOCKET_API_TOKEN=sktsec_your_api_token_here_api
sfw npm install lodash
```

#### Configuration

Create a `.sfw.config` file in your project directory or home directory:

```bash
# Required scopes: packages, entitlements:list
SOCKET_API_TOKEN=sktsec_your_api_token_here_api
```

**Per-Repository Configuration:** Using configuration files allows you to set different API tokens for different repositories, enabling you to use different Socket organizations with distinct security policies on a per-project basis.

For detailed information about all configuration options (including telemetry, custom registries, and more), see the [Configuration](Configuration) documentation.

## Caveats

Yarn v3 users may run into issues; certain configuration variables are shared between Yarn v1 and v4, but throws errors for Yarn v3. You can utilize something like this bash function to get the behavior you want through aliasing:

```bash
ORIG_YARN=$(command -v yarn)

yarn() {
  # Yarn version can vary per-directory (corepack, project-local installs, etc.)
  local yarn_version
  yarn_version=$("$ORIG_YARN" --version 2>/dev/null | head -n1)

  if [[ $yarn_version == 3.* ]]; then
    # Yarn 3.x: rewrite env vars before launching real yarn
    sfw env bash -c '
      if [ -n "${YARN_HTTPS_CA_FILE_PATH-}" ]; then
        YARN_CA_FILE_PATH=$YARN_HTTPS_CA_FILE_PATH
        unset YARN_HTTPS_CA_FILE_PATH
      fi

      exec "$0" "$@"
    ' "$ORIG_YARN" "$@"
  else
    # Non-3.x: just run the real yarn through sfw
    sfw "$ORIG_YARN" "$@"
  fi
}
```
