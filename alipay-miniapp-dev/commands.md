# Commands

This file organizes 49 CLI command details along the main flow (#3/#6/#12 are removed placeholders; 46 are actually available). Each entry contains: CLI tool spec → MCP fallback → input business fields → output business fields → skill tool output example → human-only / dangerous confirmation markers. The skill is the caller for each command; the `> command` snippets below are syntax examples of the skill calling the CLI, not commands typed by the user.

Conventions:
- CLI command prefix: `alipay-cli miniapp`
- The skill carries OAuth credentials in requests (passed through the CLI), no explicit user input needed; OAuth scope = `miniapp:all`
- Acting on behalf (C acts for B): the skill carries the principal identifier in requests (passed through the facade), the server automatically determines on-behalf semantics; the skill is unaware and does not expose it to the user
- MCP fallback: when `alipay-cli miniapp <command>` errors (CLI not installed / version too low / command unsupported) or the skill calls the tool directly, fall back to `alipay-cli mcp call miniapprelease.<method> --data '<json>'`; MCP tool method names align 1:1 with developerportal `MiniAppCliLifecycleMcpFacade` interface method names
- skill tool output examples come from Demo recordings of env1-env10 flows; actual rendering is presented to users by the skill in natural language

## CLI ↔ MCP tool method mapping

| # | CLI command | MCP tool (`miniapprelease.<method>`) | action / notes |
|---|---|---|---|
| 1 | `app create --name` | `miniapprelease.createMiniApp` | — |
| 2 | `config keysign` | `miniapprelease.configKeySign` | action=CREATE_CONFIRM_PAGE (one step; after scanning the identity verification page the platform writes the key itself) |
| 3 | `config keysign` (step2) | — | Removed (writing the key is completed by the platform after scanning the identity verification page; no separate CONFIRM) |
| 4 | `info set` | `miniapprelease.modifyBaseInfo` | action=MODIFY (dedicated to modification) |
| 5 | `info get` | `miniapprelease.queryMiniAppDetail` | includeBasicInfo=true (original modifyBaseInfo QUERY removed) |
| 6 | `info name-check` | — | Removed (renaming goes through info set; conflicts returned by modify) |
| 7 | `privacy create` | `miniapprelease.managePrivacy` | action=APPLY |
| 8 | `privacy get` | `miniapprelease.managePrivacy` | action=QUERY |
| 9 | `privacy cancel` | `miniapprelease.managePrivacy` | action=CANCEL; lightweight prompt |
| 10 | `category ls` | `miniapprelease.queryCategory` | action=QUERY_TREE |
| 11 | `category require` | `miniapprelease.queryCategory` | action=REQUIRE_QUERY |
| 12 | `category edit-url` | — | Removed (category/info modification goes through info set with categoryIds direct save); facade GET_EDIT_URL retained but the skill does not guide users to it |
| 13 | `upload --version` | `miniapprelease.uploadBuild` | — |
| 14 | `build status --version` | `miniapprelease.queryBuildStatus` | — |
| 15 | `experience create --version` | `miniapprelease.manageExperience` | action=CREATE; CLI createMiniApp app lifecycle INIT → **available** |
| 16 | `experience get` | `miniapprelease.manageExperience` | action=QUERY |
| 17 | `experience cancel` | `miniapprelease.manageExperience` | action=CANCEL |
| 18 | `audit submit --version --desc` | `miniapprelease.auditApply` | action=SUBMIT |
| 19 | `audit status --version` | `miniapprelease.auditApply` | action=QUERY |
| 20 | `version ls` | `miniapprelease.queryVersionList` | action=LIST_QUERY |
| 21 | `version show` | `miniapprelease.queryVersionList` | action=DETAIL_QUERY |
| 22 | `name modify-count` | `miniapprelease.queryNameModifyCount` | — |
| 23 | `publish online --version` | `miniapprelease.publishOnline` | — |
| 24 | `publish gray --version --ratio` | `miniapprelease.publishGray` | cancel=false |
| 25 | `publish gray cancel` | `miniapprelease.publishGray` | cancel=true |
| 26 | `safedomain add --domain` | `miniapprelease.manageSafeDomain` | action=ADD |
| 27 | `safedomain delete --domain` | `miniapprelease.manageSafeDomain` | action=DELETE |
| 28 | `safedomain ls` | `miniapprelease.manageSafeDomain` | action=QUERY |
| 29 | `version offline` | `miniapprelease.offlineVersion` | — |
| 30 | `version rollback` | `miniapprelease.rollbackVersion` | — |
| 31 | `app delete` | `miniapprelease.deleteMiniApp` | irreversible, yes confirmation |
| 32 | `app ls` | `miniapprelease.queryMiniAppList` | — |
| 33 | `app detail --app-id` | `miniapprelease.queryMiniAppDetail` | serviceConfig section already covered |
| 34 | `icp submit` | `miniapprelease.icpSubmit` | returns ICP filing page URL by default |
| 35 | `icp status` | `miniapprelease.icpStatus` | query ICP filing status |
| 36 | `icp revoke` | `miniapprelease.icpRevoke` | irreversible yes; revoke ICP filing |
| 37 | `audit cancel --version` | `miniapprelease.auditApply` | action=CANCEL; lightweight prompt |
| 38 | `audit withdraw --version` | `miniapprelease.auditApply` | action=WITHDRAW; lightweight prompt |
| 39 | `version delete --version` | `miniapprelease.deleteVersion` | irreversible yes |
| 40 | `plugin ls` | `miniapprelease.queryPluginList` | query subscribed plugin list |
| 41 | `product catalog` | `miniapprelease.queryProductCatalog` | query callable product categories (payment/private domain/public domain etc.) |
| 42 | `product ls [--category]` | `miniapprelease.queryCallableProducts` | query callable products (reuses legacy Web link ProductQueryManager) |
| 43 | `product detail --code` | `miniapprelease.queryProductDetail` | query single product details (including permission set) |
| 44 | `plugin self` | `miniapprelease.querySelfPlugins` | query own proprietary plugins (published) |
| 45 | `plugin other [--keyword]` | `miniapprelease.queryOtherPlugins` | search other plugins in plugin marketplace |
| 52 | `member invite` | `miniapprelease.memberInvite` | requires app owner/MANAGER/APP_MANAGER/DEVELOPER permission; ★human-only awaiting invitee's App confirmation |
| 53 | `member remove` | `miniapprelease.memberRemove` | requires app owner/MANAGER/APP_MANAGER/DEVELOPER permission |
| 54 | `member list` | `miniapprelease.memberList` | query member list by specified role |
| 55 | `plugin subscribe` | `miniapprelease.pluginSubscribe` | subscribe/enable plugin (idempotent, pluginVersion optional) |

MCP fallback template (example env2 create):
```bash
# primary
alipay-cli miniapp app create --name TeaTime
# fallback (CLI error / missing subcommand)
alipay-cli mcp call miniapprelease.createMiniApp --data '{"appName":"TeaTime"}'
```

## Main flow env1 · Login authorization

The skill checks login state: `alipay-cli diagnose auth --json`:
- Not logged in → `alipay-cli auth login --scope miniapp:all --json`
- Logged in but scope does not include `miniapp:all` (e.g. only `app:write`) → first `alipay-cli auth logout` to exit the current authorization (direct login would reuse the old low-scope token without upgrading scope) → then `alipay-cli auth login --scope miniapp:all --json`

Render the QR code for the user to scan and authorize. This step is not in the command table.

## Main flow env2 · Create mini program

### 1. app create

- CLI: `alipay-cli miniapp app create --name <name>`
- **Input parameters** (all basic info can be passed in one go at this step; after CLI createMiniApp the app has appStatus=ON_LINE + lifecycle INIT, and subsequent modify/experience/safedomain are all directly usable):
  - `appName` (**required**, mini program name)
  - `appEnglishName` (optional, English name)
  - `appSlogan` (optional, intro)
  - `appLogo` (optional, logo image AFTS fileKey or https URL)
  - `categoryIds` (optional, new XS format category such as `XS1014_XS2117`, no need to go through O-station category editing after creation)
  - `appDesc` (optional, description)
  - `serviceTel` (optional, customer service phone)
  - `serviceMail` (optional, customer service email)
  - Developer account (identity) = OAuth login `uid`; the skill does not accept it from input parameters / does not ask the user to input it
  - **When unsure how CLI flags correspond to fields, first check `alipay-cli miniapp app create --help` for input flag names; do not guess blindly**
- Output fields: `appId`, `appName`, status ("In development")
- skill tool output example (Demo env2):

```
> alipay-cli miniapp app create --name TeaTime
⏳ Creating mini program instance…
✅ Created successfully
   Mini program name: TeaTime
   APPID:2024090100123456
   Status: In development
   Next step: Complete API signing (config keysign)
```

After receiving `appId`, the skill automatically advances to env3 API signing.

## Main flow env3 · API signing

### 2. config keysign (generate identity verification page)

- CLI: `alipay-cli miniapp config keysign`
- MCP tool: `miniapprelease.configKeySign` (action=CREATE_CONFIRM_PAGE)
- Input parameters: `appId`, `publicKey` (**required**, RSA2 public key self-generated by the user with the official tool; the skill must first guide the user to generate it at https://opendocs.alipay.com/common/02kipk, **when publicKey is not provided the skill stops and waits for user input, strictly forbidden to call configKeySign with an empty publicKey**, otherwise CLI_KEY_SIGN_FAIL: publicKey cannot be empty), `signType` (optional, default RSA2)
- **Duplicate prevention**: skill first `app detail` → securityKeys already contains a public key → **skip env3, go directly to env4**; the skill has already successfully called configKeySign in this session (user confirmed scan succeeded) → **do not call again**, proceed to env4 (avoid redundant configKeySign after the public key is set successfully)
- Output fields: `keyConfirmToken`, `confirmPageUrl`, `qrCodeUrl`
- ★ human-only: the skill renders qrCodeUrl to the user, waits for the user to scan with the Alipay App for identity verification → the skill polls for confirmation success
- Security red lines: keys must be generated by the user themselves, the skill does not generate keys; the skill does not accept private keys
- skill tool output example (Demo env3):

```
> alipay-cli miniapp config keysign
⚠️ API signing: a user publicKey is required to generate the identity verification page. When publicKey is not provided the skill stops and waits for user input; strictly forbidden to call config keysign with an empty value (otherwise publicKey cannot be empty). Signing is not the master switch for management operations; modifyBaseInfo does not require signing first.
[Step 1] Confirm key pair
Please first use the official key tool to generate an RSA2 key pair yourself:
https://opendocs.alipay.com/common/02kipk
(The key pair must be generated by you with the official tool; the skill does not generate it on your behalf)
Already have a key pair? Enter yes to continue, enter no to view download instructions
> yes
[Step 2] Upload application public key
Please paste your application public key (starts with -----BEGIN):
> -----BEGIN PUBLIC KEY-----
> …(paste)
> -----END PUBLIC KEY-----
⏳ Generating public key confirmation page…
★ human-only: Please scan with the Alipay App for identity verification; once confirmed the public key is configured
   [skill renders QR code to user]
```

### 3. config keysign (step2) — Removed

configKeySign no longer has a separate CONFIRM step: writing the key is completed by the platform mobile gateway after scanning the identity verification page. The original step2 input `keyConfirmToken` and CONFIRM are no longer needed; API signing is complete once the user scans for identity verification.

For detailed signing interaction and key security red lines, see `appendix/security-and-identity.md`.

## Main flow env4 · Complete configuration

### 4. info set (base info modification)

> ⚠️ modifyBaseInfo returning success=true means success (info review ticket submitted or already effective); **the skill no longer calls `app detail` to verify whether the modification took effect** — while under review, base info details do not immediately show new values, so detail would misjudge as "not effective"; only the **not-yet-published app direct-effect path** updates details immediately, but the two facade return paths already distinguish success, no second detail confirmation needed.

- CLI: `alipay-cli miniapp info set --package ./chayu/` (the skill layer parses `info.json` + local screenshots)
- MCP tool: `miniapprelease.modifyBaseInfo` (action=MODIFY, dedicated to modification)
- Input parameters: `appId`, name/intro/English name/Logo(OSS)/category/customer service/service area/screenshots, `incrementalUpdate` (bool, default false; pass true for incremental update: only pass fields to change, unpassed fields are filled by the server with current values and not overwritten or cleared)
- Output fields: operation result (success/failure description)
- Pre-review validation items: validated at submit-for-review time
- **Full overwrite semantics, two anti-overwrite approaches**: modifyBaseInfo overwrites in full (unpassed fields are cleared by minicore), so either incremental or full echo-back:
  - **Incremental mode (recommended)**: pass `incrementalUpdate=true`, the skill only passes fields to change, the server fills unpassed fields from current details, not overwritten or cleared (to clear a field use full mode with an empty value).
  - **Full mode (default)**: first `app detail --app-id` to get basicInfo (appName/appEnglishName/appSlogan/appLogo/categoryIds/serviceTel/serviceMail/appDesc), replace the fields to change and **echo back all fields** including unchanged ones to modify.
  - **For categoryIds, pass through the original miniCategoryIds value returned by detail; do not concatenate/modify/omit** (mistyped or invalid category id causes INVALID_CATEGORY).
- **Rename frequency limit**: renaming is subject to a **2 times per calendar year** limit (validated only when actually renaming; changing logo/slogan/desc etc. is unrestricted; enforced by `MiniAppCheckManagerImpl.checkNameModifyCnt` per `queryNameModifyConfig` annual quota). The CLI does not set `forceModifyName` and does not auto-skip the limit (`forceModifyName=true` skips it; the CLI does not use it). Before renaming, `name modify-count` can check the remaining count.
- Apps created via CLI createMiniApp have appStatus=ON_LINE → **modifyBaseInfo available** (no need for first publish online). Incremental incrementalUpdate=true only passes fields to change (unpassed fields filled by server, not overwritten or cleared); or full mode: first app detail to get all fields, then echo back; renaming subject to 2 times per calendar year limit (non-rename unrestricted). Before modifying, the skill first `app detail` to check appStatus + `name modify-count` to determine the modifiable scope.
- Note: modifyBaseInfo only supports MODIFY; base info query uses `app detail`, name no longer validated independently (rename conflicts returned by modify itself)

### 5. info get (base info query)

- CLI: `alipay-cli miniapp app detail --app-id <id>` (original `info get` merged into `app detail`)
- MCP tool: `miniapprelease.queryMiniAppDetail` (includeBasicInfo=true)
- Input parameters: `appId`
- Output fields: base info JSON (basicInfo section: name, intro, English name, Logo, category, customer service, service area, screenshots etc.)
- Note: original `info get` → modifyBaseInfo(QUERY) removed; base info query unified to `app detail`

### 6. info name-check (Removed)

- modifyBaseInfo's NAME_CHECK is offline; renaming directly calls `info set` (modifyBaseInfo MODIFY), rename conflicts are returned as errors by modify itself, no independent pre-validation.

### 7. privacy create (privacy policy creation)

- CLI: `alipay-cli miniapp privacy create --template default`
- Input parameters: `appId`, `bundleId` (defaults to `com.alipay.alipaywallet` if not passed)
- Output fields: JSON containing the `mcpMode` switch field:
  - `mcpMode=false` (switch off, default): `{"mcpMode":false,"url":"https://open.alipay.com/develop/privacy/mini/privacyManagement?...","tips":"Please open the following link in a browser to complete privacy policy configuration"}` → skill renders the URL to the user, waits for completion in the browser
  - `mcpMode=true` (switch on): `{"mcpMode":true,"message":"Privacy policy submitted"}` → skill reads message, directly proceeds with main flow
- **skill handling logic**: after calling `privacy create`, parse the returned JSON, read the `mcpMode` field — `false` renders URL + tips for the user to operate in the browser (human-only); `true` requires no manual browser operation, read message and proceed to next step
- The switch is controlled by server-side DRM (`cliPrivacyApplyMcpMode`); the skill is unaware of switch configuration and only branches by the returned `mcpMode`

### 8. privacy get (privacy policy query)

- CLI: `alipay-cli miniapp privacy get`
- Input parameters: `appId`
- Output fields: currently effective version info
- Pre-review validation item

### 9. privacy cancel (revoke privacy policy)

- CLI: `alipay-cli mcp call miniapprelease.managePrivacy --data '{"request":{"appId":"<appId>","action":"CANCEL"}}'`
- MCP tool: `miniapprelease.managePrivacy` (action=CANCEL)
- Input parameters: `appId`
- Output fields: operation result "Privacy policy removed"
- Lightweight friendly prompt: the skill explains to the user "Revoking the effective privacy policy; after revocation there is no effective privacy version, the pre-review validation will block, and `privacy create` is required again", then executes (reversible operation, not in the hard yes list)

### 10. category ls (category tree)

- CLI: `alipay-cli miniapp category ls`
- Input parameters: `invokePid`, `isFilter` (optional)
- Output fields: category tree JSON

### 11. category require (category requirements)

- CLI: `alipay-cli miniapp category require [--app-id <id>]`
- MCP tool: `miniapprelease.queryCategory` (action=REQUIRE_QUERY)
- Input parameters: `appId` (optional), `invokePid` (when appId is not passed, query selectable categories by merchant identity)
  - Pass `appId` → query qualification requirements of selected categories for that appId
  - Don't pass `appId` → query selectable category list (by merchant identity invokePid, for viewing before selecting categories)
- Output fields: category qualification requirement list (with appId) / selectable category list (without appId)

### 12. category edit-url (Removed, phase 2 de-pagination)

> **Removed from main flow**: starting phase 2, category settings/base info modification all go through `info set` (modifyBaseInfo with `categoryIds`) direct save, no longer guiding users to a page. facade `queryCategory` GET_EDIT_URL is still retained (platform-side capability), but the skill no longer calls it.

- Category settings: use #4 `info set` to pass `categoryIds` (XS format such as `XS1014_XS2117`, multiple separated by semicolons, underscore is the level connector; never use old numeric ids or split by underscore, otherwise rcconsultcore returns `PARAMETER_ERROR:category code does not exist`)
- Base info (name/intro/Logo/customer service/description) modification: same as #4 `info set`
- The O-station edit page URL originally returned by `category edit-url` is no longer the skill's recommended path; the appendix `o-station-routing.md` removed the category section, only retaining the privacy page

## Main flow env5 · ICP filing (parallel, non-blocking)

ICP filing commands `icp submit` (#34, returns ICP filing page URL) / `icp status` (#35) / `icp revoke` (#36) see #34-36 command details below.

★ human-only: upload materials on ICP filing page + face verification + MIIT SMS verification; the skill pauses here waiting for the user to complete.

## Main flow env6 · Develop upload build

`dev init` / `dev preview` are implemented by the minidev client tool; the skill forwards such commands to the corresponding client tool for execution; first use ★ human-only: minidev scan authorization, skill waits for user authorization then continues.

### 13. upload (upload build)

Submit code to the platform for building. **Only two buildModes supported** (CODE mode removed):

| User scenario | buildMode | How to operate (skill proactive) |
|---|---|---|
| Local source project (most common) | `source_afts` ⭐ recommended (default) | skill reads user project directory → zip → CLI direct upload to AFTS (miniappskill) to get fileKey → pass `--package-url <fileKey>`. Avoids large project base64 over RPC being slow/stuck |
| Upload zip via `alipay-cli file upload` to get fileKey | `source_afts` | `alipay-cli file upload` returns **fileKey** → directly use `--build-mode source_afts --package-url <fileKey>`. ⚠️ `--scene` parameter should be `miniapp` (not `miniappskill`) |
| Instantiate from template (has templateId) | `template` | pass `--template-id <id> --version <v>` (`--template-version`/`--ext-json` optional, C acts for B add `--isv-app-id`), instantiate from template |

> ⚠️ **CODE mode removed** (bug Dima 2026092000119259666): CODE mode requires `packageUrl` to be an http URL, but CLI uploading a local zip yields an AFTS fileKey (not a URL) → SSRF `PROTOCOL_NOT_ALLOWED`. **Only supports `source_afts` (fileKey) and `template` (templateId)**. `source` (base64) is only a fallback for small projects.

**Detailed input/CLI:**

- **SOURCE_AFTS mode** ⭐ recommended (default mode):
  - CLI: `alipay-cli miniapp upload --build-mode source_afts --version 1.0.0 --package-url <fileKey>`
  - Input parameters: `appId`, `version` (required), `packageUrl` (required, **AFTS fileKey**), `bundleId`
  - Operation: CLI directly uploads source zip to AFTS to get fileKey → pass `--package-url <fileKey>` → server reads AFTS stream → zip→tar→pkgcore → build version
  - `alipay-cli file upload <zip> --scene miniapp --json` returns fileKey → directly pass to `upload --package-url <fileKey>`
  - ⚠️ `--scene` value is `miniapp` (not `miniappskill` — the latter is an internal AFTS space identifier, CLI `--scene` does not accept it)
- **TEMPLATE mode** (template instantiation, supported):
  - CLI: `alipay-cli miniapp upload --build-mode template --version 1.0.0 --template-id <id>`
  - Input parameters: `appId`, `templateId` (**required**), `version` (**required**, new version number), `templateVersion` (recommended), `extJson`, `bundleId`, `isvAppId` (required for C acts for B/hosting)
- **SOURCE mode** (small project fallback, base64 over RPC):
  - CLI: `alipay-cli miniapp upload --build-mode source --version 1.0.0 --source-zip-base64 <base64>`
  - Input parameters: `appId`, `version`, `sourceZipBase64` (required), `bundleId`
  - Server automatically strips macOS metadata (__MACOSX/.DS_Store etc., bug Dima 2026091500119063429)

> Recommended path: user has a local source project → default `source_afts`; template instantiation → `template`. **Do not use code mode (removed)**.

**Recovery process when development versions reach the limit:**

- After `uploadBuild` returns `DEV_VERSION_EXCEED_MAX_COUNT`, stop repeated uploads.
- First execute `alipay-cli miniapp version ls`, read the version list page by page, and only show version numbers with status `INIT` (in development) and creation time for the user to choose.
- Must not delete versions in `AUDITING`, `WAIT_RELEASE`, `GRAY`, `RELEASE`, `OFFLINE` or `AUDIT_OFFLINE` status.
- After the user selects a version, explicitly state "deleting a development version makes that version's build unrecoverable", get `yes`, then execute `alipay-cli miniapp version delete --version <version>`.
- After successful deletion, retry the original upload once; if still over the limit, show the version list again; no loop deletion or infinite retry.

General output fields: build status (building/completed/failed), version number, **`packageId` (build package ID, must remember, required for subsequent `build status` polling)**
- skill tool output example (Demo env6):

```
> alipay-cli miniapp upload --build-mode source_afts --version 1.0.0 --package-url <fileKey>
⏳ Uploading code…
✅ Upload complete, version 1.0.0 submitted for building
   packageId: <build package ID, required for subsequent build status>
```

### 14. build status (query build status)

- CLI: `alipay-cli miniapp build status --version 1.0.0 --package-id <packageId>`
- Input parameters: `appId`, **`version` (required, from uploadBuild version)**, `bundleId`, **`packageId` (required, from uploadBuild returned packageId; the build system polls by packageId+version)**
- ⚠️ Both `version` and `packageId` are required; missing either reports `CLI_PARAM_INVALID`; the skill carries `version` + `packageId` from the `uploadBuild` result
- Output fields: build status, version number
- skill behavior: take `packageId` from the upload result into this step; if not passed, report `packageId cannot be empty`
- skill tool output example (Demo env6):

```
> alipay-cli miniapp build status --version 1.0.0 --package-id <packageId>
⏳ Querying build status…
✅ Build complete, can generate experience version or submit for review
```

## Main flow env7 · Experience version (optional to skip)

### 15. experience create (create experience version)

- CLI: `alipay-cli miniapp experience create --version 1.0.0`
- Input parameters: `appId`, `version`, `bundleId`
- Output fields: `status`, `expSchemeUrl`, `expQrCodeUrl`, `screenshotUrl`, `version`
- **Business precondition**: app from CLI createMiniApp has lifecycle=INIT (not PREINIT) → **experience create available** (set an experience version on a built in-development version for scan preview; the experience version is "a mechanism for a registered app to preview the next version before an official update")
- skill tool output example (Demo env7):

```
> alipay-cli miniapp experience create --version 1.0.0
✅ Experience version generated, testers can scan to experience
```

### 16. experience get (query experience version)

- CLI: `alipay-cli miniapp experience get`
- Input parameters: `appId`, `version` (optional); when not passed the server automatically takes the latest version of that appId, when explicitly passed it queries by the passed version
- Output fields: `schemeUrl`, `screenshot`, `qrCodeUrl`
- skill behavior: directly allow omitting version, do not query the version list first, do not guess a version and retry; only when the server confirms there is no resolvable version, guide the user to upload build first or explicitly specify a valid version

### 17. experience cancel (cancel experience version)

- CLI: `alipay-cli miniapp experience cancel`
- Input parameters: `appId`, `version`, `bundleId`
- Output fields: operation result

## Main flow env8 · Submit for review

### 18. audit submit (submit for review)

- CLI: `alipay-cli miniapp audit submit --version 1.0.0 --desc "First release: menu browsing + ordering + self-pickup verification"`
- Input parameters: `appId`, `version` (**optional**, defaults to the current latest in-development version), `bundleId`, `auditNote`
- Output fields: pre-validation results (privacy/category/base/security scan item by item), `auditNo`, audit status (`AUDITING`), not-filed restriction flag, restriction description
- Key constraints: default no auto publish online, no expediting
- skill tool output example (Demo env8):

```
> alipay-cli miniapp audit submit --version 1.0.0 --desc "First release: menu browsing + ordering + self-pickup verification"
⏳ Pre-review validation in progress…
   ✓ Privacy policy: configured
   ✓ Category: set (1)
   ✓ Base info: name/intro/Logo/description/customer service/service area/screenshots complete
   ✓ Security scan: passed
⏳ Submitting for review…
✅ Submitted for review
   Version: 1.0.0
   Expected result in 2 business days
```

### 19. audit status (audit status query)

- CLI: `alipay-cli miniapp audit status --version 1.0.0`
- Input parameters: `appId`, `version`
- Output fields: audit status, not-filed restriction flag, restriction description (when the audit passes the skill proactively informs "without ICP filing, publish is restricted to 50 users/day")
- skill tool output example (Demo env8):

```
> alipay-cli miniapp audit status --version 1.0.0
⏳ Querying audit status…
✅ Approved
   Version: 1.0.0  Status: Approved, awaiting publish
   ⚠️ Without ICP filing, publish is restricted (50 users/day); lifted after ICP filing completes
```

## Main flow env9 · Publish

### 20. version ls (version list)

- CLI: `alipay-cli miniapp version ls`
- Input parameters: `appId`, pagination params, `bundleId` (default)
- Output fields: version list JSON
- skill tool output example (Demo env10):

```
> alipay-cli miniapp version ls
📋 Version list (TeaTime / 2024090100123456)
   1.0.0  Published online   2026-09-05
   0.9.2  Offline   2026-08-28
```

### 21. version show (version detail)

- CLI: `alipay-cli miniapp version show --version 1.0.0`
- Input parameters: `appId`, `version` (**required**, detail query is exact by version number; before calling, the skill can first `version ls` to get the version number; missing version returns CLI_PARAM_INVALID: version cannot be empty)
- Output fields: version detail JSON

### 22. name modify-count (rename remaining count)

- CLI: `alipay-cli miniapp name modify-count`
- Input parameters: `appId` (**flat input**, facade method signature `queryNameModifyCount(String appId)` has no request object; the only flat-input method in the command table, all other methods take `xxxRequest` object input)
- MCP fallback: `alipay-cli mcp call miniapprelease.queryNameModifyCount --data '{"appId":"<appId>"}'`
  - ⚠️ **Flat `{"appId":"..."}`, do not wrap in `{"request":{...}}` envelope** (wrapping causes `parameter mapping failed: no property definition for key: request`); object-input methods use the `{"request":{fields}}` envelope, flat-input methods use `{paramName:value}`
- Output fields: remaining rename count

### 23. publish online (official publish, irreversible operation friendly confirmation prompt)

> Irreversible operation friendly confirmation prompt: before execution the skill **will** first explain the impact to the user with a friendly confirmation prompt and ask for explicit `yes`; only after getting yes calls the CLI/MCP tool; if no yes is given the skill does not execute, waiting for further user instruction. See SKILL.md "Global rules → Irreversible operation confirmation rule" and appendix/dangerous-op-confirm.md.

- CLI: `alipay-cli miniapp publish online --version 1.0.0`
- Input parameters: `appId`, `version`, `bundleId` (`confirmToken` retained but ignored, server has no two-step token)
- Output fields: single call returns operation result (`confirmRequired` always false); without ICP filing goes restricted publish (50 users/day)
- Irreversible operation: the skill explains with a friendly prompt "Official publish / target version 1.0.0 / accessible to all users, continue?" → user answers yes → skill **single call direct execution**
- Details see `appendix/dangerous-op-confirm.md`
- skill tool output example (Demo env9):

```
> alipay-cli miniapp publish online --version 1.0.0
Friendly prompt: Official publish
   Target version: 1.0.0
   Operation impact: accessible to all users
[skill explains impact with friendly prompt, executes once after user answers yes]
⏳ Executing official publish…
✅ Official publish succeeded 🎉
   Version: 1.0.0  Status: Online
```

### 24. publish gray (gray release, irreversible operation friendly confirmation prompt)

> Irreversible operation friendly confirmation prompt: before execution the skill **will** first explain the impact to the user with a friendly confirmation prompt and ask for explicit `yes`; only after getting yes calls the CLI/MCP tool; if no yes is given the skill does not execute, waiting for further user instruction. See SKILL.md "Global rules → Irreversible operation confirmation rule" and appendix/dangerous-op-confirm.md.

- CLI: `alipay-cli miniapp publish gray --version 1.0.0 --ratio 10`
- Input parameters: `appId`, `version`, `bundleId`, `grayStrategy` (`confirmToken` ignored, server has no two-step token)
- Output fields: single call returns operation result
- Irreversible operation: the skill similarly asks for yes with a friendly prompt; user answers yes → skill single call direct execution; gray ratio ≤ 50, only increase not decrease
- skill tool output example (Demo env9):

```
> alipay-cli miniapp publish gray --version 1.0.0 --ratio 10
Friendly prompt: Gray publish
   Target version: 1.0.0
   Gray ratio: 10% (only increase not decrease, max 50%)
   Operation impact: 10% of users can access this version
[skill explains impact with friendly prompt, executes once after user answers yes]
⏳ Executing gray publish…
✅ Gray publish succeeded
   Version: 1.0.0  Gray ratio: 10%  Status: In gray release
```

### 25. publish gray cancel (cancel gray release, irreversible operation friendly confirmation prompt)

> Irreversible operation friendly confirmation prompt: before execution the skill **will** first explain the impact to the user with a friendly confirmation prompt and ask for explicit `yes`; only after getting yes calls the CLI/MCP tool; if no yes is given the skill does not execute, waiting for further user instruction. See SKILL.md "Global rules → Irreversible operation confirmation rule" and appendix/dangerous-op-confirm.md.

- CLI: `alipay-cli miniapp publish gray cancel`
- Input parameters: `appId`, `version`, `bundleId` (`confirmToken` ignored)
- Output fields: operation result
- Irreversible operation: skill friendly prompt asks for yes → single call direct execution; allowed without ICP filing (cancellation is not publish)

### 26. safedomain add (add domain whitelist)

- CLI: `alipay-cli miniapp safedomain add --domain api.chayu-moment.com`
- Input parameters: `appId`, `domain`
- Output fields: operation result
- **Business precondition**: app from CLI createMiniApp has appStatus=ON_LINE → **safedomain available** (no need for first publish online). `safedomain ls` (#28) query is unrestricted
- skill tool output example (Demo):

```
> alipay-cli miniapp safedomain add --domain api.chayu-moment.com
✅ Domain whitelist added: api.chayu-moment.com
```

### 27. safedomain delete (delete domain whitelist)

- CLI: `alipay-cli miniapp safedomain delete --domain <domain>`
- Input parameters: `appId`, `domain`
- Output fields: operation result
- **Business precondition: same as #26** CLI createMiniApp app ON_LINE → **safedomain available**

### 28. safedomain ls (query domain whitelist)

- CLI: `alipay-cli miniapp safedomain ls`
- Input parameters: `appId`
- Output fields: domain list JSON

## Main flow env10 · Daily management

### 29. version offline (take version offline, irreversible operation friendly confirmation prompt)

> Irreversible operation friendly confirmation prompt: before execution the skill **will** first explain the impact to the user with a friendly confirmation prompt and ask for explicit `yes`; only after getting yes calls the CLI/MCP tool; if no yes is given the skill does not execute, waiting for further user instruction. See SKILL.md "Global rules → Irreversible operation confirmation rule" and appendix/dangerous-op-confirm.md.

- CLI: `alipay-cli miniapp version offline`
- Input parameters: `appId`, `version`
- Output fields: operation result
- Irreversible operation: skill friendly prompt asks for yes → single call direct execution; taking offline is irreversible

### 30. version rollback (version rollback, irreversible operation friendly confirmation prompt)

> Irreversible operation friendly confirmation prompt: before execution the skill **will** first explain the impact to the user with a friendly confirmation prompt and ask for explicit `yes`; only after getting yes calls the CLI/MCP tool; if no yes is given the skill does not execute, waiting for further user instruction. See SKILL.md "Global rules → Irreversible operation confirmation rule" and appendix/dangerous-op-confirm.md.

- CLI: `alipay-cli miniapp version rollback`
- Input parameters: `appId`, `version`
- Output fields: operation result
- Irreversible operation: skill friendly prompt asks for yes → single call direct execution; the online version switches to the previous version
- ⚠️ Business precondition (skill must do first):
  1. skill **first calls `version ls`** to query all versions + status under that appId
  2. from the results find the **version whose current status is published online (RELEASE)** → this is the **currently online version** (the version parameter for rollback must be it, not the rollback target, but the "current published version number")
  3. show the user "Current online version: X.X.X, offline versions available for rollback: Y.Y.Y/Z.Z.Z", letting the user **choose themselves which version to roll back to**
  4. after the user selects, the skill uses the **current online version number** for `version rollback --version <current online version>` (not the user-selected rollback target version number)

  **Key**: the `version` parameter of `rollbackVersion` means the "**currently published version number**" (the server looks up that version and performs rollback for it, internally finding the previous offline version to switch), **not** the "target version number to roll back to".
  - Wrong value (passed a non-RELEASE version) → server `rollbackValidCheck` throws `CAN_NOT_ROLLBACK_WITHOUT_ONLINE` (only published versions can roll back)
  - Passing the target version → rollback server logic mismatch → may accidentally trigger other operations (e.g. Bojiang encountered "rollback failed, guiding re-publish causing failure")

- skill tool output example (Demo env10):

```
> alipay-cli miniapp version ls
📋 Version list
   1.0.0  Published online   2026-09-16
   0.9.2  Offline   2026-09-12
   0.9.0  Offline   2026-08-30
skill shows user: Current online version 1.0.0, can roll back to offline versions:
  1. 0.9.2
  2. 0.9.0
Please choose rollback target (enter index or version number):
> 1
Friendly prompt: Rollback
   Current online version: 1.0.0 → Will roll back to: 0.9.2
   Operation impact: online version will switch to 0.9.2
[skill explains impact with friendly prompt, executes once after user answers yes]
> alipay-cli miniapp version rollback --version 1.0.0
⏳ Executing rollback…
✅ Rollback succeeded
   Online version: 0.9.2
```

### 31. app delete (delete mini program instance, irreversible operation friendly confirmation prompt)

> Irreversible operation friendly confirmation prompt: before execution the skill **will** first explain the impact to the user with a friendly confirmation prompt and ask for explicit `yes`; only after getting yes calls the CLI/MCP tool; if no yes is given the skill does not execute, waiting for further user instruction. See SKILL.md "Global rules → Irreversible operation confirmation rule" and appendix/dangerous-op-confirm.md.

- CLI: `alipay-cli miniapp app delete`
- MCP tool: `miniapprelease.deleteMiniApp`
- Input parameters: `appId`
- Output fields: DangerousOpConfirmResult (`operationDesc=Delete mini program instance`); real deletion
- **After successful deletion** the skill reminds the user: this appId has been permanently deleted and is unrecoverable, a mini program cannot be created with this appId again, and all versions/experience versions/domains/privacy/ICP filing info under it have been cleared
- Precondition fail-fast (PreCheckOrchestrator.preCheckDeleteMiniApp): published online → `CLI_STATE_CONFLICT` "Please take offline first"; has experience version → `CLI_STATE_CONFLICT` "Please cancel experience version first"; type/existence validation
- Irreversible operation: skill friendly prompt "Delete mini program instance `<appId>`, deletion is unrecoverable, continue?" → user answers yes → skill single call direct execution

## Renewal flow guidance (after env1)

After env1 login authorization completes, the skill determines whether the user is "first creation" or "resuming an existing mini program":

1. **Unknown appId / renewal / user says "continue / find existing mini program"** → the skill calls `app ls` (#32) to list mini programs under the account, the user filters by appId or name and selects one → the skill calls `app detail --app-id` (#33) to pull that mini program's current details + version status → jump to the corresponding env by baseline (not signed → env3; signed not configured → env4; configured awaiting upload → env6; built → env7; in review/approved → env8/9; published online → env10).
2. **User already knows appId (provided / stated in natural language)** → the skill directly calls `app detail --app-id` (#33) to pull baseline → jump to the corresponding env by baseline.
3. **First time / `app ls` returns an empty list** → the skill no longer calls detail, proceeds to env2 create.

After each main flow node the skill may optionally call `app detail` to pull status again as a checkpoint, confirming the previous step took effect (e.g. after create success verify appId appears in detail; after audit submit verify audit status appears in the versions list). Whether to call detail is decided by the skill based on "whether baseline verification is needed"; not mandatory for every env.

### 32. app ls (query mini program list under account)

- CLI: `alipay-cli miniapp app ls [--app-id <id>] [--name <keyword>] [--page-no <n>] [--page-size <n>]`
- Input parameters: optional `appId` (exact match), `appName` (fuzzy match, case-insensitive), `appStatus` (filterable status), pagination `pageNo` (default 1) / `pageSize` (default 20)
- Output fields: `items` (List[{appId, appName, appStatus, appLogo, appEnglishName, appDesc, oid}]), `totalCount`, `pageNo`, `pageSize`
- skill behavior: empty list → proceed to env2 create; non-empty → render the list to the user to select appId/name and continue the subsequent flow

skill tool output example (renewal scenario):

```
> alipay-cli miniapp app ls
📋 Your mini programs (2 total):
   APPID              Name                 Status
   2024090100123456  TeaTime              Published online
   2024080100666077  Phase 2 Shop         In development
   0. Create a new mini program
skill asks user: Which one to continue? (enter APPID or name, or enter 0 to create new)
> 2024090100123456
```

### 33. app detail (query single mini program details)

- CLI: `alipay-cli miniapp app detail --app-id <id> [--bundle-id <bid>] [--include-versions] [--include-privacy] [--include-experience] [--include-safedomain] [--version-limit 5]`
- Input parameters: `appId` (required), `bundleId` (optional, default com.alipay.alipaywallet), 8 include switches (default includeBasicInfo=true, includeVersions=true, includePrivacyStatus=true, includeSafeDomain=true; the rest default false), `versionLimit` (default 5)
- Output fields: `basicInfo`({appId, appName, appEnglishName, slogan, logo, desc, appStatus, categoryIds, serviceTel, serviceMail, serviceArea, oid, createTime}), `versions`(List[{versionNo, status, bundleId, createTime}]), `privacyStatus`({configured, onlineVersionNo}), `experience`({expVersionNo, expQrCodeUrl, expSchemaUrl}), `safeDomains`(List<String>), `securityKeys`/`serviceConfig` placeholders available=false
- skill behavior: read baseline, infer current progress from version status/privacy/domain/experience version, automatically jump to the corresponding env; if the env is already completed the skill tells the user "this mini program is published online/in review" etc. and does not proceed
- Ownership verification: the server verifies appId ownership by identityContext.uid, non-ownership AUTH_FAIL

skill tool output example (query "TeaTime" details):

```
> alipay-cli miniapp app detail --app-id 2024090100123456
📋 Mini program details
   APPID    : 2024090100123456
   Name     : TeaTime
   Status   : Published online
   Category : Food & Beverage - Tea
   Service phone : 0571-28001234
   Recent versions:
     - 1.0.0  Published online   2026-09-05
     - 0.9.2  Offline   2026-08-28
   Domain whitelist: api.chayu-moment.com
   Privacy policy  : Configured (version v2.0)
skill infers: this mini program is published online, can jump to env10 daily management (offline/rollback/delete)
```

## Main flow env5 · ICP filing details

### 34. icp submit (ICP filing submit)

- CLI: `alipay-cli mcp call miniapprelease.icpSubmit --data '{"request":{"appId":"<appId>"}}'`
- MCP tool: `miniapprelease.icpSubmit`
- Input parameters: `appId`, `entityType` (optional, entity type), `legalPersonName`/`legalPersonIdCard`/`legalPersonPhone` (optional, legal representative info), `mainCategory` (optional, main category), `provinceId` (optional, province)
- Output fields: JSON containing the `mcpMode` switch field:
  - `mcpMode=false` (switch off, default): `{"mcpMode":false,"url":"https://open.alipay.com/platform/portal/icp.htm?appId=...","tips":"Please open the following link in a browser to submit ICP filing materials (requires uploading materials + face verification + MIIT SMS verification)"}` → skill renders URL to the user, ★human-only waiting for browser completion
  - `mcpMode=true` (switch on): `{"mcpMode":true,"message":"..."}` → CLI direct structured submission (not yet integrated in phase 3, returns prompt info)
- **skill handling logic**: after calling `icp submit`, parse the returned JSON, read the `mcpMode` field — `false` renders URL + tips for the user to operate in the browser (human-only); `true` reads message and proceeds
- The switch is controlled by server-side DRM (`cliIcpSubmitMcpMode`); the skill is unaware of switch configuration and only branches by the returned `mcpMode`

### 35. icp status (ICP filing status query)

- CLI: `alipay-cli mcp call miniapprelease.icpStatus --data '{"request":{"appId":"<appId>"}}'`
- MCP tool: `miniapprelease.icpStatus`
- Input parameters: `appId`
- Output fields: ICP filing status JSON
- The skill informs the user based on the `registrationStatus` field (INITIAL=not filed / AUDITING=in review / SUCCESS=approved / FAIL=rejected); `registrationSubStatus` is for auxiliary reference only and may be inconsistent with `registrationStatus`

### 36. icp revoke (ICP filing revoke, irreversible operation friendly confirmation prompt)

> Irreversible operation friendly confirmation prompt: before execution the skill **will** first explain the impact to the user with a friendly confirmation prompt and ask for explicit `yes`; only after getting yes calls the CLI/MCP tool; if no yes is given the skill does not execute, waiting for further user instruction. See SKILL.md "Global rules → Irreversible operation confirmation rule" and appendix/dangerous-op-confirm.md.

- CLI: `alipay-cli mcp call miniapprelease.icpRevoke --data '{"request":{"appId":"<appId>"}}'`
- MCP tool: `miniapprelease.icpRevoke`
- Input parameters: `appId`
- Output fields: operation result (calls `MiniRegistrationFacade.cancelRegistrationInfoAudit` to revoke the ICP filing review application)
- Irreversible operation: skill friendly prompt "Revoke ICP filing review application; after revocation the ICP filing must be resubmitted, continue?" → user answers yes → skill single call direct execution

## env8 supplement · Submit withdrawal/return

### 37. audit cancel (cancel audit)

- CLI: `alipay-cli mcp call miniapprelease.auditApply --data '{"request":{"appId":"<appId>","action":"CANCEL","version":"1.0.0"}}'`
- MCP tool: `miniapprelease.auditApply` (action=CANCEL)
- Input parameters: `appId`, `version`, `bundleId`
- Output fields: AuditApplyResult (`auditStatus=CANCELED`); withdraw the version under review
- Lightweight friendly prompt: the skill explains to the user "Withdraw the review of this version; after withdrawal you can modify and resubmit for review", then executes (reversible, not in the hard yes list)

### 38. audit withdraw (return to development)

- CLI: `alipay-cli mcp call miniapprelease.auditApply --data '{"request":{"appId":"<appId>","action":"WITHDRAW","version":"1.0.0"}}'`
- MCP tool: `miniapprelease.auditApply` (action=WITHDRAW)
- Input parameters: `appId`, `version`, `bundleId`
- Output fields: AuditApplyResult (`auditStatus=WITHDRAWN`); return the version under review to development
- Lightweight friendly prompt: the skill explains "Return this version to development; you can re-upload build and submit for review", then executes

## env10 supplement · Delete development version

### 39. version delete (delete development version, irreversible operation friendly confirmation prompt)

> Irreversible operation friendly confirmation prompt: before execution the skill **will** first explain the impact to the user with a friendly confirmation prompt and ask for explicit `yes`; only after getting yes calls the CLI/MCP tool; if no yes is given the skill does not execute, waiting for further user instruction.

- CLI: `alipay-cli mcp call miniapprelease.deleteVersion --data '{"request":{"appId":"<appId>","version":"1.0.0"}}'`
- MCP tool: `miniapprelease.deleteVersion`
- Input parameters: `appId`, `version`, `bundleId`
- Output fields: DangerousOpConfirmResult (`operationDesc=Delete development version`); delete in-development version
- Irreversible operation: skill friendly prompt "Delete in-development version `<version>`, the build will be lost, continue?" → user answers yes → skill single call direct execution
- **Precondition status prompt**: before calling, the skill first runs `version show --version <version>` to confirm the version is in "In development" status; versions not in "In development" status (submitted for review/published online/offline) cannot be deleted, returning `CAN_NOT_DELETE_WITHOUT_DEV_STATUS`

## env4 supplement · Plugin/callable product query

### 40. plugin ls (query plugin subscription list)

- CLI: `alipay-cli mcp call miniapprelease.queryPluginList --data '{"request":{"appId":"<appId>"}}'`
- MCP tool: `miniapprelease.queryPluginList`
- Input parameters: `appId`
- Output fields: plugin subscription list JSON; empty list returns `[]`

### 41. product ls (query callable product list)

- CLI: `alipay-cli mcp call miniapprelease.queryCallableProducts --data '{"request":{"appId":"<appId>","category":"<category>","pageNo":1,"pageSize":20}}'`
- MCP tool: `miniapprelease.queryCallableProducts`
- Input parameters: `appId`, `category` (optional), `pageNo` (default 1), `pageSize` (default 20)
- Output fields: callable product list JSON; empty returns `[]`

## env4 supplement · Member management (requires app owner/MANAGER/APP_MANAGER/DEVELOPER permission)

> Member management (developer member/experience member/app administrator/data viewer/custom gray).
> Auth: only the **app owner account** can operate; non-owner returns `CLI_AUTH_FAIL` (no member management permission).
> `memberType` uses `InviteRoleEnum` name: `DEVELOPER` (developer member)/`EXPERIENCER` (experience member)/`MANAGER` (app administrator)/`DATA_VIEWER` (data viewer)/`CUSTOM_GRAY_MEMBER` (custom gray).

### 42. member invite (invite member)

- CLI: `alipay-cli mcp call miniapprelease.memberInvite --data '{"request":{"appId":"<appId>","inviteLogonId":"<account>","memberType":"<role>"}}'`
- MCP tool: `miniapprelease.memberInvite`
- Input parameters: `appId`, `inviteLogonId` (invitee Alipay login account, email/phone), `memberType`
- Output fields: `Member invitation sent, awaiting invitee confirmation in Alipay App`
- ★ human-only: after the invitation is sent the invitee must confirm in Alipay App; the skill pauses waiting for user confirmation
- **Invite administrator (MANAGER)**: requires the app owner account to operate; a non-owner account (only MANAGER/DEVELOPER role) inviting MANAGER returns "Inviting an administrator requires the app owner account; your permissions are insufficient"; inviting DEVELOPER/EXPERIENCER is not subject to this restriction

### 43. member remove (remove member)

- CLI: `alipay-cli mcp call miniapprelease.memberRemove --data '{"request":{"appId":"<appId>","userId":"<userId>","memberType":"<role>"}}'`
- MCP tool: `miniapprelease.memberRemove`
- Input parameters: `appId`, `userId` (removed member userId, obtained from `member list` result, not the login account), `memberType`
- Output fields: `Member removed`

### 44. member list (query member list)

- CLI: `alipay-cli mcp call miniapprelease.memberList --data '{"request":{"appId":"<appId>","memberType":"<role>"}}'`
- MCP tool: `miniapprelease.memberList`
- Input parameters: `appId`, `memberType` (role to query)
- Output fields: member list JSON array, elements {userId, logonId, nickName, portrait, status, gmtJoin, gmtInvite, role}; empty list returns `[]`

## env4/capability supplement · Callable products (category/list/detail)

> Callable product category/list/detail reuses the legacy Web site capability link (ProductQueryManager + pdcore catalog), does not go through abilitycore.

### 45. product catalog (query callable product categories)

- CLI: `alipay-cli mcp call miniapprelease.queryProductCatalog --data '{"request":{"appId":"<appId>"}}'`
- MCP tool: `miniapprelease.queryProductCatalog`
- Input parameters: `appId` (required)
- Output fields: category list JSON array, elements contain catalogId/catalogName/sortOrder (payment/private domain/public domain/marketing/funds/membership/credit/security/other etc.)

### 46. product ls (query callable product list)

- CLI: `alipay-cli mcp call miniapprelease.queryCallableProducts --data '{"request":{"appId":"<appId>"}}'`
- MCP tool: `miniapprelease.queryCallableProducts`
- Input parameters: `appId` (required), `category`/`pageNo`/`pageSize` (optional)
- Output fields: product list JSON array, elements contain productCode/productName/productDesc; empty list returns `[]`

### 47. product detail (query callable product details)

- CLI: `alipay-cli mcp call miniapprelease.queryProductDetail --data '{"request":{"appId":"<appId>","productCode":"<code>","packageCodes":["<code>"]}}'`
- MCP tool: `miniapprelease.queryProductDetail`
- Input parameters: `appId` (required), `productCode` (required), `packageCodes` (optional, package binding code list)
- Output fields: product details JSON, containing productCode/productName/productDesc/permissions (permission set list containing permissionName/permissionCode/permissionDesc)

## env4/capability supplement · Subscribable plugins (own/other)

> Plugins are divided into own (published plugins under your account) and other (plugin marketplace search); the two query links are separate.

### 48. plugin self (query own plugins)

- CLI: `alipay-cli mcp call miniapprelease.querySelfPlugins --data '{"request":{"pageNo":1,"pageSize":10}}'`
- MCP tool: `miniapprelease.querySelfPlugins`
- Input parameters: `appId` (optional), `pageNo`/`pageSize` (optional, default 1/10); oid automatically taken from identity context
- Output fields: own plugin list JSON array, elements contain pluginId/pluginName/pluginDesc/pluginOid/serviceCode

### 49. plugin other (search marketplace plugins)

- CLI: `alipay-cli mcp call miniapprelease.queryOtherPlugins --data '{"request":{"appId":"<appId>","keyword":"<kw>","pageNo":1,"pageSize":5}}'`
- MCP tool: `miniapprelease.queryOtherPlugins`
- Input parameters: `appId` (required), `keyword`/`pageNo`/`pageSize` (optional, default 1/5)
- Output fields: `{totalCount:N, values:[{pluginId,pluginName,pluginDesc,pluginOid,serviceCode,pluginDetailUrl,binded,hasBindingHistory,supportMarketList}]}`

## env4/capability supplement · Subscription: plugin subscription

> Plugin subscription/enabling is an idempotent operation: none in use → add and enable, existing → change status + update expiry date.

### 50. plugin subscribe (plugin subscribe/enable)

- CLI: `alipay-cli mcp call miniapprelease.pluginSubscribe --data '{"request":{"appId":"<appId>","pluginId":"<id>"}}'`
- MCP tool: `miniapprelease.pluginSubscribe`
- Input parameters: `appId`, `pluginId` (required), `pluginVersion`/`pluginDeployVersion`/`sourceFrom`/`runModeType`/`orderChannel`/`gmtActive`/`gmtInvalid` (optional; gmtActive/Invalid format yyyy-MM-dd HH:mm:ss); pluginVersion not required
- Output fields: operation result string "Plugin subscribed/enabled"; underlying plugin count/version conflict BizException passed through to the CLI

## Not covered / TODO

The following commands are currently not covered and will be supplemented later:

- `dev init` / `dev preview` (env6) — client minidev tool, skill forwards minidev commands to the client tool
- `auth login` (env1) — CLI client OAuth, skill calls `alipay-cli auth login --scope miniapp:all`
