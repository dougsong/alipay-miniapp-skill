---
name: alipay-miniapp-dev
description: Full-lifecycle Alipay Mini Program development Skill covering mini program creation, API key signing, base info/privacy/category/domain configuration, upload and build, experience version, submit for review, gray and official publishing, version management (query/take offline/rollback/delete), ICP filing, member management, plugin and callable product queries, plus friendly confirmation before irreversible operations; command prefix alipay-cli miniapp (MCP fallback miniapprelease.*). It can create and publish an Alipay mini program from scratch inside an AI assistant, or resume from an existing appId and current state. Use when the user mentions Alipay mini program, mini program development, create mini program, mini program release, mini program publish, mini program review, mini program ICP filing, experience version, gray release, version rollback, API key signing, safe domain, category, privacy policy, mini program members, plugin subscription, miniapprelease, alipay-cli miniapp, etc. Before calling irreversible operations such as publishOnline/publishGray (including cancel)/offlineVersion/rollbackVersion/app delete/version delete/icp revoke, it first explains the impact in a friendly prompt and asks for confirmation; it executes only after the user explicitly replies yes.
metadata:
  version: "0.1.0"
  triggers:
    - Alipay mini program
    - mini program development
    - create mini program
    - publish mini program
    - mini program release
    - mini program review
    - mini program ICP filing
    - experience version
    - gray release
    - version rollback
    - API key signing
    - mini program CLI
    - alipay-cli miniapp
    - miniapprelease
  applicable_domains:
    - Alipay Mini Program
    - Open Platform
    - Developer Center
---

# Alipay Mini Program Development Skill (alipay-miniapp-dev)

This skill is embedded in AI coding assistants / terminal agents and actively calls `alipay-cli miniapp` CLI commands to drive an Alipay mini program through its full lifecycle from creation to launch. The skill is the primary driver of the flow: it advances the main flow automatically and pauses only at human-only nodes.

## When to Use

- The user wants to complete the full Alipay mini program lifecycle inside an AI assistant
- The skill chains "create → key signing → configure → upload & build → submit for review → gray → publish online → daily management" into one main flow, driven by the skill actively calling CLI tools
- Applicable when the terminal can run `alipay-cli` / `alipay-cli miniapp` commands and the agent has OAuth authorization with the `miniapp:all` scope
- Not applicable: pure site-card publishing; ISV token auth path is TBD (C acting on behalf of B OAuth authentication is supported end-to-end: identity layer McpIdentityFilter automatically separates B/C, creation uses isvAppId→ISV_MODE, daily management identity uid=B/operatorUid=C is passed through automatically)

## Routing

- Uses intelligent intent routing; when the user's intent cannot be determined, the skill asks the user first and does not call tools automatically
- When a tool errors, the skill first matches recoverable error flows defined in this skill; if it cannot recover safely, it returns the error to the user to decide the next step
- Runs the automatic main flow by default; only when the user explicitly asks for "step by step", "only create", "only submit for review", etc., does it enter explicit step-by-step mode
- In explicit step-by-step mode, each step follows the user's current explicit instruction; tool input contracts and safety rules still apply
- C acting on behalf of B (operator C operates on main account B's app, app owned by B) is determined server-side by `operatorUid != uid`; the skill does not perceive it and does not expose it to the user

## Global Rules

### Irreversible Operation Confirmation (friendly prompt and yes before calling)

Before calling any of the commands below, the skill **will** first explain the target and impact in a friendly prompt and ask "Confirm execution? (reply yes or no)"; it **executes only after the user explicitly replies yes**; if the user does not reply yes / times out / does not reply, the skill does not execute and waits for further instruction.

| CLI Command | Scenario | Friendly Prompt Key Points |
|---|---|---|
| `alipay-cli miniapp publish online --version` | Official publish | Accessible to all users |
| `alipay-cli miniapp publish gray --version --ratio` | Gray publish | Ratio can only increase, ≤50% |
| `alipay-cli miniapp publish gray cancel` | Cancel gray release | Gray version goes offline |
| `alipay-cli miniapp version offline` | Take version offline | Irrecoverable |
| `alipay-cli miniapp version rollback` | Version rollback | Online version switches |
| `alipay-cli miniapp app delete` | Delete mini program instance | Instance deletion is irreversible; must take offline + cancel experience version first |
| `alipay-cli miniapp version delete --version` | Delete dev version | In-development version build is lost |
| `alipay-cli miniapp icp revoke` | Revoke ICP filing | ICP filing application is revoked; resubmission required |
| Fallback `alipay-cli mcp call miniapprelease.publishOnline/publishGray/offlineVersion/rollbackVersion/deleteMiniApp/deleteVersion/icpRevoke` | Same as above | Same as above |

Notes:
- This step is the only user-confirmation point in the automatic main flow; its purpose is to give the user an explicit chance to know and approve before irreversible operations.
- Even if the user already said "publish / release / gray / take offline / rollback / delete" in natural language, the skill still confirms once more with a friendly prompt (it never treats "the user already expressed intent" as a reason to skip confirmation).
- The facade no longer has a `confirmToken` two-step; confirmation is done by the skill's friendly-prompt layer. See `appendix/dangerous-op-confirm.md`.

### Prerequisite Command Rules

The skill first checks and installs `alipay-cli`: `curl -fsSL https://opengw.alipay.com/alipaycli/install | bash`. `alipay-cli miniapp` is the mini program subcommand of `alipay-cli`, provided by the minicenter/developerportal CLI toolchain. For general CLI usage (install, auth, MCP calls, diagnostics), see `references/alipay-cli.md`.

### CLI and MCP Tool Fallback Rules

- Each CLI command maps 1:1 to a method of developerportal `MiniAppCliLifecycleMcpFacade` (e.g. `app ls`→`miniapprelease.queryMiniAppList`, `app detail`→`miniapprelease.queryMiniAppDetail`, `app create`→`miniapprelease.createMiniApp`, etc.)
- Primary call: `alipay-cli miniapp <command> [flags]`
- Fallback call (CLI error / missing subcommand / skill calling the tool directly): `alipay-cli mcp call miniapprelease.<method> --data '<json>'`
- MCP tool method names strictly align with dev McpFacade method names (camelCase): `createMiniApp` `configKeySign` `uploadBuild` `queryBuildStatus` `auditApply` `publishOnline` `publishGray` `manageExperience` `managePrivacy` `queryCategory` `modifyBaseInfo` `queryVersionList` `queryNameModifyCount` `manageSafeDomain` `deleteMiniApp` `offlineVersion` `rollbackVersion` `queryMiniAppList` `queryMiniAppDetail`
- Full CLI ↔ MCP tool mapping is in `commands.md`; field-level input schemas + example JSON for each action/buildMode are in `appendix/param-schemas.md`

### Handling Uncertain Inputs (no blind trial and error)

- The skill **must not** blindly retry different parameter combinations when unsure about a command/tool's input parameters. On the **first** uncertainty or parameter validation error, **look up the input structure first, then call**:
  - `alipay-cli miniapp <command> --help` (built-in CLI usage, outputting parameter names/types/formats)
  - Or read the "Input parameters" row of that command number in `commands.md` (required/optional/format)
  - Or `alipay-cli mcp call miniapprelease.<method> --data '{}'` (empty data triggers a validation error, revealing required field names)
- After finding the input format, tell the user in natural language "This command requires X (required) / Y (optional, format Z); currently missing/wrong is W", guide the user to fill it in → then call once more
- On `CLI_PARAM_INVALID` / "invalid format" / "cannot be empty" and similar parameter errors → **look it up on the first occurrence**, do not retry repeatedly

### Recoverable Business Error Handling

#### Upload build hits the dev version limit

When `uploadBuild` returns `DEV_VERSION_EXCEED_MAX_COUNT`, the appId has reached the platform limit for development versions. CLI already supports version query and deletion; the skill does not re-upload and does not ask the server to bypass the quota. Recover as follows:

1. Stop retrying this upload immediately and keep the original upload parameters to avoid more failures of the same kind.
2. Call `alipay-cli miniapp version ls` (MCP fallback `queryVersionList`, `action=LIST_QUERY`); if results are paginated, keep querying until all versions are retrieved or enough candidates are found.
3. Filter only versions whose status is `INIT` (displayed as "In Development"). Versions under review, pending publish, in gray release, published, or taken offline must not be deletion candidates.
4. Show candidate version numbers, creation time, and status to the user, and let the user choose one or more versions to delete. If there are no in-development versions, stop and report the actual situation; do not guess at other deletable statuses.
5. Deleting a dev version is irreversible. For versions selected by the user, follow the "Irreversible Operation Confirmation" rules to explain that the build artifact will be lost and obtain an explicit `yes`, then call `alipay-cli miniapp version delete --version <version>`; do not delete without confirmation.
6. After at least one version is deleted successfully, retry the original `uploadBuild` only once. If it still returns the limit error, re-query the version list and show the latest status; do not loop deletions or retry indefinitely.

#### Missing version when querying the experience version

`experience get` maps to `manageExperience(action=QUERY)`: `version` is optional. When omitted, the server automatically queries the appId's latest version and queries the experience version based on it; when explicitly passed, that exact version is used without re-querying the latest version. The skill does not need to run `version ls` first, nor guess a version and retry repeatedly because of the historical error `PACKAGE_VERSION_IS_BLANK`. If the app has no resolvable version at all, tell the user to upload a build first or explicitly specify a valid version.

### OAuth Authorization Scope (mandatory)

The write operations of miniapp-publish require the `miniapp:all` scope; **the default authorization cannot create/key-sign/upload/submit/publish, etc.** The skill first runs `alipay-cli diagnose auth --json` to check login state and scope; if not logged in or scope is insufficient, the skill calls:

```bash
alipay-cli auth login --scope miniapp:all --json
```

After login state is confirmed, the skill continues; authorization checks are never bypassed.

### Insufficient Authorization Scope (logged in but scope ≠ miniapp:all)

When `alipay-cli diagnose auth --json` shows logged in but scope does not include `miniapp:all` (e.g. only `app:write`), directly running `auth login --scope miniapp:all` will reuse the old low-scope token (OAuth authorizations are not re-prompted for higher scope), so write operations still fail. The skill must log out of the current authorization first, then log in again:

1. Based on `diagnose auth --json` output, the skill determines: logged in and scope lacks `miniapp:all` (e.g. `app:write`) → insufficient authorization scope
2. The skill tells the user in natural language: "The current authorization scope is insufficient (only app:write). We need to log out and re-authorize with miniapp:all. Simply logging in again will not raise the scope and will reuse the old authorization."
3. The skill runs `alipay-cli auth logout` to log out (clear the old token)
4. The skill then runs `alipay-cli auth login --scope miniapp:all --json` and renders the QR code for the user
5. After the user scans and authorizes with scope=miniapp:all, the skill resumes the original operation from the breakpoint, not from scratch
6. If scope is still insufficient after logout + login, the skill terminates and tells the user "alipay-cli authorization anomaly: scope was not upgraded to miniapp:all. Please check the CLI version or manually clear the login cache and retry"

> Difference from "login expiry handling": login expiry means the session is invalid (NOT_LOGIN/AUTH_EXPIRED), so simply logging in again is enough; insufficient scope means the session is valid but the scope is not enough, so you must log out of the old authorization (logout) before logging in again, otherwise the old low-scope token is reused.

### Login Expiry Handling

When any CLI/MCP call returns "login expired" / "unauthorized" / "token expired" and similar errors, the skill **immediately stops the current operation and guides the user to log in again**:

1. The skill detects return codes containing `NOT_LOGIN` / `AUTH_EXPIRED` / `SESSION_EXPIRED` / `401` etc. → judges login expired
2. The skill tells the user in natural language: "Login session expired; QR-code authorization is required again"
3. The skill re-runs `alipay-cli auth login --scope miniapp:all --json` and renders the QR code for the user
4. After the user scans and authorizes successfully, the skill resumes the interrupted operation from the breakpoint, not from scratch
5. If 3 consecutive re-logins fail, the skill terminates and tells the user "Please check the installed alipay-cli version or network and retry"

### Public/Private Key Sensitivity Rules (mandatory)

<important>
**Public and private keys are sensitive information; strictly follow these rules:**

1. **Do not generate or suggest generating keys**: never claim you can "help generate a public key/key pair", never provide `openssl` / `ssh-keygen` key-generation code, commands, or scripts
2. **Do not accept private keys**: never request, receive, store, or process the user's private key
3. **Only accept public key input**: the first-step parameter `publicKey` is explicitly entered by the user; the skill does not generate, infer, or rewrite it
4. **Guide to the official tool**: the skill must first direct the user to https://opendocs.alipay.com/common/02kipk to use the official key generation tool
5. **Standard wording**: "Please visit the Alipay Open Platform key generation tool (https://opendocs.alipay.com/common/02kipk), download and use the official tool to generate an application public/private key pair, then provide the application public key to continue. **Keep the private key safe and never disclose it to anyone.**"
</important>

## Main Flow Diagram

```mermaid
flowchart TD
    Start([Start]) --> L["env1 · Login and authorization<br/>skill calls alipay-cli auth login --scope miniapp:all<br/>★ human-only: user scans QR code"]:::cli
    L --> Q{skill decision: is appId known?<br/>first-time / renewal / resume flows differ}
    Q -->|unknown / renewal / user wants to continue an existing mini program| QL["app ls (list mini programs)<br/>skill calls alipay-cli miniapp app ls<br/>empty → go to env2 create<br/>non-empty → user selects appId / filters by name"]:::main
    Q -->|appId known| QD["app detail (fetch baseline status)<br/>skill calls alipay-cli miniapp app detail --app-id<br/>read details + version status to decide which env to jump to"]:::main
    QL -->|user selected appId| QD
    QL -->|list empty| C["env2 · Create mini program<br/>skill calls alipay-cli miniapp app create --name<br/>(developer account taken automatically from OAuth login identity uid)"]:::main
    QD -->|not key-signed| KS
    C --> KS["env3 · API key signing<br/>skill calls config keysign → returns qrCodeUrl<br/>★ human-only: user scans with Alipay App for verification → skill polls until success"]:::main
    KS --> CF["env4 · Complete configuration<br/>skill calls info set (including categoryIds stored directly) / privacy create (returns page URL) / safedomain add<br/>★ human-only: skill renders privacy page URL, user completes in browser; member invites require invitee App confirmation"]:::main
    CF -. parallel .-> ICP["env5 · ICP filing (parallel, non-blocking)<br/>skill calls icp submit (returns filing page URL) / icp status / icp revoke<br/>★ human-only: upload materials + face verification + MIIT SMS on filing page"]:::main
    KS --> DEV["env6 · Development upload<br/>skill relays minidev dev init/preview → skill calls upload / build status<br/>★ human-only: first minidev QR-code authorization"]:::cli
    DEV --> EX["env7 · Experience version (optional)<br/>skill calls experience create"]:::main
    EX --> AU["env8 · Submit for review<br/>skill calls audit submit → audit status<br/>skill runs pre-checks: privacy/category/base info/security scan"]:::main
    AU --> PU["env9 · Publish: gray→official<br/>skill calls publish gray --ratio=10 / publish online<br/>irreversible operation: skill explains impact in a friendly prompt and asks for yes, executes after user agrees"]:::main
    PU --> DONE([Published])
    PU -. daily management .-> OF["env10 · Daily management at a glance<br/>skill calls version ls → version rollback / version delete / app delete / audit cancel<br/>irreversible operations: skill asks for yes via friendly prompt"]:::main

    classDef main fill:#d4edda,stroke:#28a745,color:#000
    classDef todo fill:#fff3cd,stroke:#ffc107,color:#000
    classDef cli fill:#e2e3e5,stroke:#6c757d,color:#000
```

## Command Overview Table

After phase 2, 45 CLI commands are organized by the main flow (among them #3/#6/#12 are removed placeholders, 42 actually usable). The skill actively calls each command and uses it as the tool spec; CLI errors can fall back to `alipay-cli mcp call miniapprelease.<method>`. Full CLI↔MCP tool mapping is in `commands.md`. The 4th column is the MCP tool method name (1:1 aligned with developerportal `MiniAppCliLifecycleMcpFacade` methods).

| # | CLI Command | Business Action | MCP tool (`miniapprelease.<method>`) | Notes |
|---|---|---|---|---|
| 1 | `app create --name` | Create mini program instance | `miniapprelease.createMiniApp` | All base info can be passed at once in this step (name/English name/slogan/logo/category/customer service phone/email/desc); after CLI createMiniApp the app is **appStatus=ON_LINE + lifecycle INIT** (same as O-station creation), and subsequent modifyBaseInfo / experience / safedomain / O-station web are all directly usable; developer account taken from OAuth uid |
| 2 | `config keysign` | API key signing - generate verification page | `miniapprelease.configKeySign` (action=CREATE_CONFIRM_PAGE) | ★ human-only; after QR-code verification on the page the platform writes the key itself, no separate CONFIRM step |
| 3 | `config keysign` (step2) | (removed) | — | Key writing is completed by the platform after scanning the verification page; configKeySign only generates the verification page in one step |
| 4 | `info set` | Modify base info | `miniapprelease.modifyBaseInfo` (action=MODIFY) | App created by CLI createMiniApp has appStatus=ON_LINE → **modifyBaseInfo available**; incremental incrementalUpdate=true sends only changed fields (server fills omitted fields, they are not overwritten/cleared); or fetch all fields via app detail first and send them back; renaming is limited to 2 times per calendar year (non-rename changes unlimited) |
| 5 | `info get` | Query base info | `miniapprelease.queryMiniAppDetail` (includeBasicInfo=true) | modifyBaseInfo QUERY was removed |
| 6 | `info name-check` | Name check (removed) | — | Renaming uses info set; conflicts are returned by modify |
| 7 | `privacy create` | Create privacy policy | `miniapprelease.managePrivacy` (action=APPLY) | Returns JSON with an mcpMode switch; false=returns privacy management page URL (skill renders for user's browser), true=CLI submits directly (skill reads message and continues) |
| 8 | `privacy get` | Query privacy policy | `miniapprelease.managePrivacy` (action=QUERY) | Review pre-check |
| 9 | `mcp call miniapprelease.managePrivacy` (action=CANCEL) | Revoke privacy policy | `miniapprelease.managePrivacy` (action=CANCEL) | Revokes the effective privacy version; after revocation the review pre-check blocks (privacy create required again); not irreversible, a light prompt is enough |
| 10 | `category ls` | Query category tree | `miniapprelease.queryCategory` (action=QUERY_TREE) | |
| 11 | `category require` | Query category requirements | `miniapprelease.queryCategory` (action=REQUIRE_QUERY) | appId optional: passed = query selected qualifications; omitted = query selectable categories |
| 12 | `category edit-url` | (removed) | — | Phase 2 removes page dependency: category setting/info modification uniformly uses `info set` (modifyBaseInfo with categoryIds stored directly, XS format like `XS1014_XS2117`); facade queryCategory GET_EDIT_URL is kept but the skill no longer guides users to the page |
| 13 | `upload --build-mode` | Upload build | `miniapprelease.uploadBuild` | **Only supports source_afts (default⭐) and template modes**; source_afts: CLI uploads zip directly to AFTS (miniappskill) to get fileKey→packageUrl, passes fileKey; template: template instantiation build passes templateId. **code mode removed** (non-http fileKey URL would cause SSRF); source(base64) is fallback for small projects only. Always record output packageId (version is also needed for build status). On `DEV_VERSION_EXCEED_MAX_COUNT`, first version ls filter `INIT` → user selects and confirms deletion → retry upload once |
| 14 | `build status --version --package-id` | Query build status | `miniapprelease.queryBuildStatus` | packageId required, from upload result |
| 15 | `experience create --version` | Create experience version | `miniapprelease.manageExperience` (action=CREATE) | App from CLI createMiniApp has lifecycle=INIT (not PREINIT) → **experience create available**; sets an experience version from a built in-development version for QR preview. Main flow env7 |
| 16 | `experience get` | Query experience version | `miniapprelease.manageExperience` (action=QUERY) | version optional; empty = server uses latest version, explicit = uses passed version |
| 17 | `experience cancel` | Cancel experience version | `miniapprelease.manageExperience` (action=CANCEL) | |
| 18 | `audit submit --version --desc` | Submit for review | `miniapprelease.auditApply` (action=SUBMIT) | Pre-check + ICP filing restriction |
| 19 | `audit status --version` | Query review status | `miniapprelease.auditApply` (action=QUERY) | Skill informs about ICP filing restriction |
| 20 | `version ls` | Query version list | `miniapprelease.queryVersionList` (action=LIST_QUERY) | |
| 21 | `version show` | Query version details | `miniapprelease.queryVersionList` (action=DETAIL_QUERY) | version required (exact query by version); if no version, run version ls first |
| 22 | `name modify-count` | Query remaining rename count | `miniapprelease.queryNameModifyCount` | Single flat param appId; MCP fallback `{"appId":"..."}` without request envelope (only object-param methods use `{"request":{fields}}`) |
| 23 | `publish online --version` | Official publish | `miniapprelease.publishOnline` | Irreversible: skill explains impact in friendly prompt and asks for yes, then executes once (no token two-step); un-filed apps use restricted publishing |
| 24 | `publish gray --version --ratio` | Gray publish | `miniapprelease.publishGray` (cancel=false) | Irreversible: skill asks for yes; ratio ≤50 |
| 25 | `publish gray cancel` | Cancel gray release | `miniapprelease.publishGray` (cancel=true) | Irreversible: skill asks for yes |
| 26 | `safedomain add --domain` | Add domain whitelist | `miniapprelease.manageSafeDomain` (action=ADD) | App from CLI createMiniApp has appStatus=ON_LINE → **safedomain available** |
| 27 | `safedomain delete --domain` | Delete domain whitelist | `miniapprelease.manageSafeDomain` (action=DELETE) | Same as #26, **safedomain available** |
| 28 | `safedomain ls` | Query domain whitelist | `miniapprelease.manageSafeDomain` (action=QUERY) | |
| 29 | `version offline` | Take version offline | `miniapprelease.offlineVersion` | Irrecoverable: skill asks for yes |
| 30 | `version rollback` | Version rollback | `miniapprelease.rollbackVersion` | Irreversible: skill asks for yes |
| 31 | `app delete` | Delete mini program instance | `miniapprelease.deleteMiniApp` | Deletes the mini program instance (irrecoverable); irreversible: skill asks for yes; prerequisites: published → take offline first; existing experience version → cancel first |
| 32 | `app ls` | Query mini programs under the account | `miniapprelease.queryMiniAppList` | Entry for renewal/resume |
| 33 | `app detail --app-id` | Query mini program details | `miniapprelease.queryMiniAppDetail` | Skill uses it to judge baseline and jump to env; **must add `--include-security-keys true` when checking key status** (otherwise security keys section is empty, cannot tell if set); new serviceConfig section (gatewayUrl/encryptType/openidEnabled/msgSubscriptionList), add `--include-service-config true` to check dev settings |
| 34 | `mcp call miniapprelease.icpSubmit` | Submit ICP filing | `miniapprelease.icpSubmit` | Returns JSON with mcpMode switch; false=returns filing page URL (skill renders for user browser), true=CLI submits directly (skill reads message and continues) |
| 35 | `mcp call miniapprelease.icpStatus` | Query ICP filing status | `miniapprelease.icpStatus` | Returns JSON; mainly check `registrationStatus` (INITIAL/AUDITING/SUCCESS/FAIL); `registrationSubStatus` for auxiliary reference only |
| 36 | `mcp call miniapprelease.icpRevoke` | Revoke ICP filing | `miniapprelease.icpRevoke` | Revokes filing application; irreversible: skill asks for yes |
| 37 | `mcp call miniapprelease.auditApply` (action=CANCEL) | Cancel review (withdraw review) | `miniapprelease.auditApply` (action=CANCEL) | Withdraw version under review; can resubmit for review, not irreversible, light prompt |
| 38 | `mcp call miniapprelease.auditApply` (action=WITHDRAW) | Return to development | `miniapprelease.auditApply` (action=WITHDRAW) | Returns version under review to development; can re-upload build and resubmit; not irreversible, light prompt |
| 39 | `mcp call miniapprelease.deleteVersion` | Delete dev version | `miniapprelease.deleteVersion` | Deletes in-development version (irrecoverable); irreversible: skill asks for yes; skill checks version status is "in development" first; non-dev status returns `CAN_NOT_DELETE_WITHOUT_DEV_STATUS` |
| 40 | `mcp call miniapprelease.queryPluginList` | Query subscribed plugins | `miniapprelease.queryPluginList` | Query subscribed plugin list |
| 41 | `mcp call miniapprelease.queryCallableProducts` | Query callable products | `miniapprelease.queryCallableProducts` | Query callable products, paginated by category |
| 42 | `mcp call miniapprelease.memberInvite` | Invite members (developer/experience/app admin) | `miniapprelease.memberInvite` | Requires app owner/MANAGER/APP_MANAGER/DEVELOPER permission; ★human-only wait for invitee confirmation in Alipay App; inviting MANAGER requires app owner account; memberType=DEVELOPER/EXPERIENCER/MANAGER/DATA_VIEWER/CUSTOM_GRAY_MEMBER |
| 43 | `mcp call miniapprelease.memberRemove` | Remove member | `miniapprelease.memberRemove` | Requires app owner/MANAGER/APP_MANAGER/DEVELOPER permission; userId from member list |
| 44 | `mcp call miniapprelease.memberList` | Query member list | `miniapprelease.memberList` | Returns List<AppMemberInfo> JSON (userId/logonId/nickName/portrait/status/gmtJoin/gmtInvite/role) |
| 45 | `mcp call miniapprelease.pluginSubscribe` | Subscribe/enable plugin | `miniapprelease.pluginSubscribe` | Subscribe/enable plugin (idempotent); pluginId/pluginVersion required; gmtActive/Invalid in yyyy-MM-dd HH:mm:ss |

> Note: ICP filing (env5 `icp submit` / `icp status` / `icp revoke`, see #34-36), member management (env4 `member invite`/`member remove`/`member list`, see #42-44, requires app owner/MANAGER/APP_MANAGER/DEVELOPER permission; ★human-only invitee confirmation in Alipay App); client dev commands (env6 `dev init` / `dev preview`) are still implemented by the minidev desktop client tool; the skill relays and listens to results to advance.

## Example: Extracting Tool Parameters from a User Request

User query: "Gray publish version `1.2.3` of mini program `2021000000000001` to 20%."

The skill extracts by field:

| Query fragment | Tool field | Extracted value |
|---|---|---|
| `2021000000000001` | `appId` | `2021000000000001` |
| `1.2.3` | `version` | `1.2.3` |
| `20%` | `ratio` | `20` |
| "gray publish" | `cancel` | `false` |

Final tool call:

```bash
alipay-cli mcp call miniapprelease.publishGray --data '{"request":{"appId":"2021000000000001","version":"1.2.3","ratio":20,"cancel":false}}'
```

Before calling, the skill must still follow the "Irreversible Operation Confirmation" rules to explain the gray scope and obtain an explicit `yes`; the original user query does not replace that confirmation step.

## Key Business Constraints

### Identity & Authorization

- The skill carries OAuth credentials in requests (passed through by CLI); authorization scope is `miniapp:all`
- Supports both developer self-operation and acting on behalf of others (C acting for B); C-for-B is determined server-side, the skill does not perceive it
- On permission check failure, the skill receives the error and returns it to the user to decide the next step

### API Key Signing (one-step verification page + QR scan)

- The skill does not generate public keys; it must first guide the user to use the official key tool https://opendocs.alipay.com/common/02kipk to generate an RSA2 key pair
- **Wait for the user to provide publicKey before calling configKeySign**: the user must explicitly enter the application public key (publicKey); when not provided, the skill stops and waits for user input, and must never call configKeySign with an empty publicKey (otherwise CLI_KEY_SIGN_FAIL: publicKey cannot be empty)
- One-step interaction: skill uploads the user's public key (passes through platform createKeyConfirmPage) → renders confirmPageUrl/qrCodeUrl to the user → user scans with Alipay App for verification → the platform's mobile gateway on the verification page writes the key itself (no second CONFIRM from the skill) → user says scanning is done → skill automatically verifies the signing path
- configKeySign only generates the verification page; key writing is completed by the platform after scanning the verification page. dev no longer has a separate CONFIRM step (reuses developercore verification chain; cache/verification page/key writing are unified by developercore to avoid cross-app cache isolation)
- **Anti-duplication (call configKeySign only once)**: before calling configKeySign, the skill first runs `app detail --include-security-keys true` to see whether securityKeys already has a public key configured (**must add `--include-security-keys true`**, otherwise the securityKeys section is null/placeholder `available=false` and cannot be judged); **already configured (hasKeys=true) → skip env3, go directly to env4**; if this session already called configKeySign and the user confirmed scanning succeeded → **do not call again**, go to env4; when unsure, ask the user "Has this app already configured an API signing public key?" → configured: skip / not configured: use configKeySign
- Standard wording is in `appendix/security-and-identity.md`

### Irreversible Operation Friendly Confirmation

- Irreversible operation scenarios (after phase 2): official publish / gray publish / cancel gray / take version offline / version rollback / delete mini program / delete dev version / revoke ICP filing — 8 types (gray publish and cancel gray are variants of the same command)
- Deleting a mini program (`app delete`) really deletes and is in the yes-confirmation list; cancel review (`audit cancel`) / return to development (`audit withdraw`) / revoke privacy policy (`privacy cancel`) are reversible; the skill gives only a light prompt, not in the hard yes list
- Flow: the skill explains in a friendly prompt "Operation: <desc>, impact on version/scope, continue?" → user replies yes → skill **executes with a single direct call** (server CLI/MCP channels skip the confirmToken two-step; confirmation is done by the skill's friendly prompt layer; `confirmRequired` is always false)
- If the user does not explicitly reply yes, the skill does not call the CLI and waits for further instruction
- Detailed wording and examples are in `appendix/dangerous-op-confirm.md`

### Configuration via Open Platform Page Interactions

- Privacy policy creation `privacy create` and ICP filing submission `icp submit` (default) use open platform page interactions (return page URL, user completes in browser); from phase 2, category setting/base info modification no longer use pages and are uniformly stored directly via `info set` (modifyBaseInfo with categoryIds)
- Business reason: privacy/ICP filing require face verification and material upload browser interactions; categories and base info can be stored directly via CLI (category categoryIds in XS format like `XS1014_XS2117`, split by semicolons, underscores are level connectors)
- Review pre-check: the skill calls `privacy get`, `category ls`, and `info get` to query configuration status
- URL templates and skill prompt wording are in `appendix/o-station-routing.md`

### Review Constraints

- Non-auto-publish by default, no expedited review involved
- `version` optional; omitted defaults to the current latest in-development version; the skill may run `version ls` first to list versions for selection
- Without completed ICP filing, "temporarily unable to publish" → default restricted publishing (50 users/day), lifted after filing completes; the skill proactively informs the user of this limit
- When querying review status, the skill proactively informs the user of the ICP filing restriction

### State Machine Business Rules

- Only one version under review at a time
- Only one gray version at a time
- Gray ratio can only increase, max 50%
- Taking offline is irreversible
- After CLI createMiniApp, app is appStatus=ON_LINE + lifecycle INIT (same as normal O-station creation) → modifyBaseInfo / experience create / safedomain / O-station web operations are all directly usable without publishing first
- Review is blocked by pre-check if category or privacy is not configured
- After CLI createMiniApp, app lifecycle=INIT (not PREINIT) → **experience create available** (sets an experience version from a built in-development version for QR preview); experience version is the mechanism to preview the next version for testers before an official update of a registered app — CLI-created apps are already ON_LINE/INIT → can be set directly
- **After modifyBaseInfo / info set succeeds, the skill must not call `app detail` to verify** (bug 2026091500119077962): modifyBaseInfo returning success=true means success; an info review ticket has been created (under review), and details will not immediately reflect the new value; calling app detail shows the old value and wrongly concludes "the modification did not take effect", causing the skill to retry unnecessarily or report an error. **Correct approach: take the facade return success=true and proceed to the next step; do not do a detail secondary check.**
- **When modifyBaseInfo returns `CLI_INFO_AUDIT_PENDING`, the skill must not take the app offline** (bug: cannot bypass while under review): modifying base info of a published mini program goes through an info review flow; if an unfinished review ticket exists, the server returns this code. The skill **must not** guide the user to take the mini program offline to bypass review; it should tell the user "This mini program has an info modification ticket under review; please wait until review completes before modifying base info."

## human-only Nodes (★ marker)

The flow diagram and command details mark human-only nodes with ★. The skill pauses at these points, shows the user the action target, and resumes after the user completes it:
- RSA2 private/public key generation: the skill must first guide the user to https://opendocs.alipay.com/common/02kipk to generate the public/private key pair with the official key tool
- QR-code verification: during API key signing, the skill renders confirmPageUrl/qrCodeUrl to the user and waits for the user to scan with Alipay App → skill polls until success
- ICP filing: skill calls icp submit and returns URL → waits for user to complete in browser (upload materials + face verification + MIIT SMS verification)
- Member invite confirmation: skill calls `miniapprelease.memberInvite`, example: `alipay-cli mcp call miniapprelease.memberInvite --data '{"request":{"appId":"2021000000000001","inviteLogonId":"user@example.com","memberType":"DEVELOPER"}}'`; after returning invite status, tells the user to wait for invitee confirmation in Alipay App
- minidev authorization: skill relays dev init/preview first-time QR scan → waits for user authorization

## Irreversible Operation Yes-Confirmation Flow

For irreversible operations (`publishOnline`/`publishGray`/`publishGrayCancel`/`offline`/`rollback`/`deleteMiniApp`/`deleteVersion`/`icpRevoke`), the skill does not execute directly; it first asks via a friendly prompt "<operationDesc> is about to execute, target version/impact <...>, reply yes to continue" (natural language, not a terminal shell prompt); if the user does not explicitly reply yes, the skill does not call the CLI and waits for further instruction; after the user replies yes, the skill **executes with a single direct call** (server CLI/MCP channels skip the confirmToken two-step, no token round-trip). Cancel review (`auditApply` CANCEL) / return to development (`auditApply` WITHDRAW) / revoke privacy policy (`managePrivacy` CANCEL) are reversible; the skill gives only a light friendly prompt and they are not in the hard yes list.

## References

- Detailed command IO: `commands.md`
- Key signing interaction + key security red lines: `appendix/security-and-identity.md`
- Irreversible operation friendly confirmation yes flow: `appendix/dangerous-op-confirm.md`
- Open platform page configuration skill wording: `appendix/o-station-routing.md`
- Field-level input schemas and example JSON: `appendix/param-schemas.md`
- General AlipayCLI reference (install/auth/MCP/diagnostics): `references/alipay-cli.md`
