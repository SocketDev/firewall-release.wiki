# Socket Firewall Wrapper Mode

Socket Firewall's wrapper mode provides the simplest way to run package manager commands through the security proxy. In this mode, the CLI automatically handles proxy setup, certificate generation, environment configuration, and cleanup - requiring minimal configuration from the user.

## Installation

There is not currently a formal installation mechanism. Simply download the latest `sfw` binaries from the [releases page](https://github.com/SocketDev/firewall-release/releases), rename to `sfw` or `sfw.exe`, set as executable (on Linux/Mac), and place it somewhere in your PATH.

## Basic Usage

Run any package manager command through the proxy:

```bash
# Basic usage
sfw npm install lodash
sfw pip install requests

# Check local package manager cache for policy violations
sfw --check-cache npm install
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
export SOCKET_API_KEY=sktsec_your_api_key_here_api
sfw npm install lodash
```

#### Configuration File
Create a `.sfw.config` file in your project directory or home directory:

```bash
SOCKET_API_KEY=sktsec_your_api_key_here_api
```

**Per-Repository Configuration:** Using configuration files allows you to set different API tokens for different repositories, enabling you to use different Socket organizations with distinct security policies on a per-project basis.

### Configuration File Loading Order

The proxy loads configuration from multiple sources in this order:
1. `.sfw.config` (current directory)
2. `.env.local` (current directory) 
3. `.env` (current directory)
4. `.sfw.config` (home directory)
