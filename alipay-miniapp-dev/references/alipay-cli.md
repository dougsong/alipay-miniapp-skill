# Alipay CLI Reference

> Guide to using the Alipay open platform command-line tool, intended as a reference for AI Agents / Skills. Covers installation, authentication, MCP tool invocation, file upload, and diagnostics.

## Overview

Alipay CLI (`alipay-cli`) is the terminal tool for the Alipay open platform. It helps developers complete OAuth 2.0 Device Flow authentication, invoke MCP (Model Context Protocol) tools, upload files, and run environment diagnostics from the command line.

## Features

- **OAuth 2.0 Device Flow authentication**: Full implementation of PKCE + RFC 8628, supports interactive and non-interactive login (the latter aimed at CI/CD and AI Agent integration).
- **MCP tool invocation**: Supports listing and invoking tools, with tool names in the format `<server>.<tool>`; supports anonymous tools (no login required).
- **Diagnostics tool**: Built-in network / auth / config / all four diagnostic categories.
- **Dual output modes**: Human-readable format and `--json` structured output.
- **Secure storage**: System keyring (keyring) preferred, encrypted file (file) as fallback.
- **dry-run preview**: login / logout / mcp / file commands support previewing requests without actually sending them.

## Installation

```bash
# Install the latest version (recommended)
curl -fsSL https://opengw.alipay.com/alipaycli/install | bash

# Install a specific version
curl -fsSL https://opengw.alipay.com/alipaycli/install | bash -s -- v1.0.0

# Verify
alipay-cli version
```

## Global flags

All commands share the following flags.

| Flag | Short | Description |
| --- | --- | --- |
| `--json` | `-j` | JSON output mode (easy for scripts/Agents to parse) |
| `--dry-run` | — | Preview the request without actually sending it (login/logout/mcp/file) |

## Command reference

### login — Login / authorization

```bash
alipay-cli login [flags]
```

| Flag | Description |
| --- | --- |
| `--non-interactive` | Non-interactive mode (for CI/CD or Agent integration); without this flag, defaults to interactive |
| `--complete` | Check the authorization status of a non-interactive login (single check, **no polling**; must be called repeatedly until it succeeds) |
| `--scope` | OAuth scope (overrides the default in the config file) |

**Interactive flow** (default): CLI generates PKCE parameters → calls the device authorization endpoint to obtain `device_code` and the verification URL → user completes authorization in the browser → CLI polls the token endpoint waiting for authorization to complete → saves credentials to secure storage.

**Non-interactive flow** (Agent integration scenarios, two steps):

```bash
# Step 1: Initiate login (if a session exists, short-circuit and return already_logged_in; otherwise return device_code and the verification URL)
alipay-cli login --non-interactive --json
# Existing session: {"success":true,"data":{"status":"already_logged_in","scope":"app:read","expires_at":"2026-05-12T10:00:00Z"}}
# No session: {"success":true,"data":{"device_code":"...","verification_url":"https://...","verification_code":"XXXX-XXXX","expires_in":600,"interval":5}}

# Step 2: Guide the user to open verification_url in a browser to complete authorization, then poll to check the status
alipay-cli login --complete --json
# Authorization pending: {"success":true,"data":{"status":"pending","code":"authorization_pending","message":"Authorization pending","action":"RETRY","interval":5}}
# Authorization complete: {"success":true,"data":{"status":"logged_in","scope":"app:read","expires_at":"2026-05-12T10:00:00Z"}}
```

### logout — Logout

```bash
alipay-cli logout
```

Revokes the server-side token and clears the local session. Supports `--dry-run` preview.

### mcp — MCP tool invocation

```bash
# List the available tools for a server
alipay-cli mcp list <server>

# Invoke a tool
alipay-cli mcp call <server>.<tool> -d '<json-params>'

# Preview the request (not actually sent)
alipay-cli mcp call <server>.<tool> -d '<json-params>' --dry-run
```

`mcp call` flags:

| Flag | Short | Description |
| --- | --- | --- |
| `<server>.<tool>` | — | Positional argument, full tool name, e.g. `apprelease.queryApplicationInfo` |
| `--data` | `-d` | Request parameters (JSON format) |

Key points:

- The tool name must be in `<server>.<tool>` format, otherwise an error is returned.
- Tools prefixed with `alipay-anonymous-sandbox.` can be invoked **without logging in**.
- You can use `mcp list <server>` first to discover the available tools for that server.

Examples:

```bash
# List the tools of the apprelease server
alipay-cli mcp list apprelease

# Invoke apprelease.queryApplicationInfo
alipay-cli mcp call apprelease.queryApplicationInfo -d '{"request":{"appId":"2021006129682469"}}'

# Invoke an anonymous sandbox tool (no login required)
alipay-cli mcp call alipay-anonymous-sandbox.createAnonymousSandbox -d '{}'
```

### file — File operations

```bash
# Upload a file (--scene is a required flag)
alipay-cli file upload <file-path> --scene <scene-name>
```

| Flag | Short | Description |
| --- | --- | --- |
| `<file-path>` | — | Positional argument, path of the file to upload |
| `--scene` | `-s` | Business scenario (required), e.g. `payMerchantcodeSkill` |

Supports `--dry-run` preview.

### diagnose — Diagnostics

```bash
alipay-cli diagnose <command>
```

| Subcommand | Description |
| --- | --- |
| `network` | Network diagnostics: DNS, API gateway connectivity, OAuth server reachability, health check endpoint |
| `auth` | Authentication diagnostics: session status, token validity, credential storage read/write test |
| `all` | Run all diagnostics |

Diagnostic results support `--json` output.

```bash
alipay-cli diagnose all --json
alipay-cli diagnose network
```

### version / whoami

```bash
alipay-cli version    # Version information
alipay-cli whoami     # Current login status information
```

## Exit codes

Exit codes are uniformly mapped by middleware, ranging from 0–7:

| Exit code | Description |
| --- | --- |
| 0 | Success |
| 1 | General error |
| 2 | Argument error |
| 3 | Authentication error |
| 4 | Permission error |
| 5 | Configuration error |
| 6 | API error |
| 7 | I/O error |

## Troubleshooting

### Login failure: keyring unavailable

```
Error: failed to initialize application context: keyring not available
```

**Solution**: Ensure the system keyring service is available, or run `alipay-cli diagnose auth --json` to get structured troubleshooting information.

### Token expired

```bash
alipay-cli diagnose auth    # Check session status
alipay-cli login            # Log in again
```

### Network connectivity issues

```bash
alipay-cli diagnose network
```

## Agent integration guidelines

When embedding Alipay CLI in an AI Agent / Skill, it is recommended to follow these conventions:

1. **Use `--json` output consistently**: Supported by all commands, making programmatic parsing easy. Errors are also returned as JSON without directly terminating the process; exit codes are handled uniformly by middleware.
2. **Use the two-step non-interactive login**: `login --non-interactive --json` to get device_code/verification_url → guide the user to authorize → repeatedly call `login --complete --json` to check until `status` is not `pending`. Note that `--complete` is a single check, not polling.
3. **Pass JSON to MCP tools with `-d`**: `mcp call <server>.<tool> -d '<json>' --json`. First use `mcp list <server>` to discover the available tools.
4. **Anonymous tools require no login**: Tools prefixed with `alipay-anonymous-sandbox.` can be invoked directly, suitable for scenarios that do not require user identity (e.g. creating an anonymous sandbox).
5. **Preview before executing**: Use `--dry-run` to preview the request that will be sent, and make the actual call only after confirming it is correct (avoid accidental operations such as file upload or token revocation).
6. **Rely on exit codes to determine the result**: 0 success; 3=authentication failure, log in again; 6=API error, check the parameters; see the exit code table for the other codes.
7. **Diagnostics as a fallback**: For network/authentication/configuration anomalies, prefer `diagnose all --json` to get structured troubleshooting information.
