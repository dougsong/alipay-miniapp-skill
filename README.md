# Alipay Mini Program Development Skill

An Agent Skill (`alipay-miniapp-dev`) for AI coding assistants and terminal agents that drives the `alipay-cli miniapp` CLI to take an Alipay Mini Program through its full lifecycle, from creation to launch.

Extracted from Alipay Open Platform's official `alipay-onboarding` plugin (v0.0.7) — specifically its `miniapp-publish` sub-skill — and packaged as a standalone, installable Skill covering mini program development, release, and management.

## Capabilities

- **Create a mini program**: `app create` (name, logo, categories, customer service info, etc.)
- **API key signing**: guides users to generate an RSA2 key pair with the official key tool, generates a verification page via `config keysign`, then verifies the public key written after QR-code identity verification
- **Basic configuration**: base info `info set`, privacy policy `privacy create/get/cancel`, category queries `category ls/require`, safe domains `safedomain add/delete/ls`
- **Upload & build**: `upload` (source_afts / template modes), `build status`; when the dev-version quota is hit, lists `INIT` versions, asks for confirmation, deletes selected ones, then retries upload once
- **Experience version**: `experience create/get/cancel`
- **Submit for review**: `audit submit/status/cancel/withdraw`, with pre-check guidance for privacy / category / base info / security scan
- **Publish & version management**: `publish gray` / `publish online` / `publish gray cancel`, `version ls/show/offline/rollback/delete`
- **ICP filing**: `icp submit/status/revoke`
- **Members & plugins**: `member invite/remove/list`, `plugin ls/self/other/subscribe`, `product catalog/ls/detail`
- **Safety guardrails**: 8 irreversible operations (publish online, publish gray, cancel gray, take offline, rollback, delete mini program, delete dev version, revoke ICP filing) require a friendly explanation and an explicit `yes` from the user first; the Skill never generates or accepts private keys — only the user-provided public key

## Repository Structure

```
alipay-miniapp-skill/
├── README.md
├── LICENSE
└── alipay-miniapp-dev/
    ├── SKILL.md                         # Entry point: routing, main-flow diagram, global rules, command list
    ├── commands.md                      # 46+ CLI command details and CLI ↔ MCP mapping
    ├── appendix/
    │   ├── dangerous-op-confirm.md      # Irreversible-operation confirmation rules
    │   ├── o-station-routing.md         # Dual-mode handling for privacy / ICP filing pages
    │   ├── param-schemas.md             # Field-level input schemas and examples for miniapprelease.*
    │   └── security-and-identity.md     # Key-signing flow, identity & authorization, key security red lines
    └── references/
        └── alipay-cli.md                # General Alipay CLI reference (install / auth / MCP / diagnostics)
```

## Prerequisites

1. `alipay-cli` available in your terminal:

   ```bash
   curl -fsSL https://opengw.alipay.com/alipaycli/install | bash
   alipay-cli version
   ```

2. OAuth authorization with the `miniapp:all` scope (required for write operations):

   ```bash
   alipay-cli diagnose auth --json
   alipay-cli auth login --scope miniapp:all --json
   ```

   If you are already logged in but the scope is insufficient (e.g. only `app:write`), run `alipay-cli auth logout` first, then log in again — otherwise the old low-scope token is reused.

3. The `minidev` client tool installed locally for the dev-upload stage (`dev init` / `dev preview` are implemented by minidev).

## Installation

Copy the `alipay-miniapp-dev` directory into your agent/client's skills directory, for example:

```bash
# Qoder
cp -r alipay-miniapp-dev ~/.qoder-cn/skills/

# Claude Code
cp -r alipay-miniapp-dev ~/.claude/skills/
```

Or clone the repo directly:

```bash
git clone https://github.com/dougsong/alipay-miniapp-skill.git ~/.qoder-cn/skills/alipay-miniapp-dev
```

The installed directory name should match `name: alipay-miniapp-dev` in `SKILL.md`.

## Usage Examples

Just describe your goal in the chat, for example:

- "Create an Alipay mini program named TeaTime and complete API key signing"
- "Publish version `1.2.3` of mini program `2021000000000001` to 20% via gray release"
- "Check the review status and ICP filing status of this mini program"
- "Upload the frontend build output in the current directory and create an experience version"

The Skill drives the main flow automatically (create → key signing → configure → upload & build → experience version → submit for review → gray/official publish → daily management). It pauses only at human-only nodes such as QR-code identity verification, browser-based privacy/ICP filing pages, and invitee confirmation. Before any irreversible operation it explains the impact and waits for your `yes`.

## Notes

- Public/private keys are sensitive: this Skill never generates keys and never accepts private keys. Generate an RSA2 key pair with the [Alipay Open Platform key generation tool](https://opendocs.alipay.com/common/02kipk) and provide only the application public key to the Skill.
- The secondary confirmation for irreversible operations only applies inside Skill-driven flows; do not bypass the Skill by running those CLI commands directly in a shell.
- Mini programs without a completed ICP filing are published under restricted release (50 users/day) by default, which is lifted after filing completes.
- Gray release ratio can only increase (never decrease) and is capped at 50%; only one gray version and one version under review can exist at a time.

## Attribution & License

Content is adapted from Alipay Open Platform's official `alipay-onboarding` plugin v0.0.7 (`miniapp-publish` sub-skill and the `alipay-cli.md` common reference), repackaged as a standalone Skill with adapted entry metadata. Business rules and command details are subject to Alipay Open Platform's official documentation and actual `alipay-cli` output.

Licensed under the [MIT License](LICENSE).
