# API Parameter Schemas and Examples (miniapprelease.*)

This appendix covers all 30 methods of `developerportal MiniAppCliLifecycleMcpFacade` one by one, providing:
- Input parameter field tables (required / optional / default / format)
- One example JSON for each `action` / `buildMode` / `cancel` variant, usable directly with `alipay-cli mcp call miniapprelease.<method> --data '<json>'`

Field validation follows the **actual code in minicenter `MiniAppCliLifecycleFacadeImpl`** (dev is a thin pass-through wrapper and performs no field-level validation except for `configKeySign` and `manageExperience`). There are no JSR-303 annotations; all validation is done imperatively in the impl with `StringUtils.isBlank()`.

---

## Common Conventions

### identityContext (not passed by CLI)

The identity context is **not part of the dev request DTO**; it is written to a ThreadLocal by the dev `McpIdentityFilter`, read by the impl body, converted to the minicenter `IdentityContext` via `IdentityContextConverter`, and injected. CLI callers neither need to nor can pass it.

dev→minicenter field mapping:

| dev field | minicenter field |
|---|---|
| `uid` | `uid` |
| `operatorUid` | `operatorUid` |
| `authUid` | `authUid` |
| `oid` | `principalOid` |
| `pid` | `operatorPid` |

### Common fields (inherited from `AbstractMiniAppCliRequest`)

| Field | Type | Required | Notes |
|---|---|---|---|
| `appId` | String | Depends on method | Mini program appId (marked in each method's table; not passed for `createMiniApp`, auto-generated) |
| `isvAppId` | String | Optional | ISV shadow app appId (passed through for C acting on behalf of B; `createMiniApp` uses `ISV_MODE` when present and `SELF_MODE` when empty) |
| `invokePid` | String | Optional | Caller PID (used when filtering category queries by PID) |
| `sourceChannel` | String | Optional | Channel source tag, default `"CLI"` (tagged only by `createMiniApp`) |

### Global defaults

| Default | Value | Used by |
|---|---|---|
| sourceChannel | `CLI` | createMiniApp |
| appSlogan | `Mini program introduction to be improved` | createMiniApp (filled in when the slogan is empty) |
| appDesc | `Mini program under development; detailed introduction to be improved.` | createMiniApp (filled in when the description is empty) |
| bundleId | `com.alipay.alipaywallet` | Multiple methods (Alipay client) |
| version (CODE/SOURCE build) | `0.0.1` | uploadBuild CODE/SOURCE |
| mainUrl (CODE/SOURCE build) | `/index.html` | uploadBuild CODE |

### Irreversible operation confirmToken (global note)

The `confirmToken` field of irreversible operations (`publishOnline` / `publishGray` / `offlineVersion` / `rollbackVersion` / `deleteMiniApp` / `deleteVersion` / `icpRevoke`) is **completely ignored by the server** — execution is single-step and direct, with no two-step confirmation flow.

- `DangerousOpConfirmResult.confirmRequired` is always `false`
- `DangerousOpConfirmer` (the ZCache two-step implementation) is never injected or called (dead code)
- Skill-layer usage: after the skill uses a friendly prompt to explain the impact to the user and the user confirms "yes", it **calls the facade directly in a single call**; passing or omitting `confirmToken` has no effect

### Error code constants

| Value | Meaning |
|---|---|
| `CLI_PARAM_INVALID` | Invalid parameters |
| `CLI_AUTH_FAIL` | Authentication failed |
| `CLI_DANGEROUS_CONFIRM` | Dangerous operation confirmation failed |
| `CLI_KEY_SIGN_FAIL` | Key signing identity verification failed |
| `CLI_INTERNAL_ERROR` | Internal error |
| `CLI_NOT_SUPPORTED` | Not supported (e.g. `configKeySign` on the minicenter side, `icpSubmit` MCP structured submission not integrated in Phase 3) |
| `CLI_STATE_CONFLICT` | State machine conflict |

---

## action / buildMode Enum Quick Reference

| Method | Field | Enum values | Default |
|---|---|---|---|
| `uploadBuild` | `buildMode` | `SOURCE_AFTS` / `TEMPLATE` / `SOURCE`(fallback) | `SOURCE_AFTS` |
| `auditApply` | `action` | `SUBMIT` / `QUERY` / `CANCEL` / `WITHDRAW` | `SUBMIT` |
| `manageExperience` | `action` | `CREATE` / `QUERY` / `CANCEL` | Required |
| `managePrivacy` | `action` | `APPLY` / `QUERY` / `CANCEL` | Required |
| `queryCategory` | `action` | `QUERY_TREE` / `REQUIRE_QUERY` / `GET_EDIT_URL` | `QUERY_TREE` |
| `queryVersionList` | `action` | `LIST_QUERY` / `DETAIL_QUERY` | `LIST_QUERY` |
| `manageSafeDomain` | `action` | `ADD` / `DELETE` / `QUERY` | Required |
| `publishGray` | `cancel` | `true` / `false` | `false` |
| `configKeySign` | `action` | `CREATE_CONFIRM_PAGE` | Required |

---

## 1. createMiniApp

`miniapprelease.createMiniApp`

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `appName` | String | **Required** | — | Mini program name (3-30 characters) |
| `appEnglishName` | String | Optional | null | English name |
| `appSlogan` | String | Optional | `Mini program introduction to be improved` | Slogan |
| `appLogo` | String | Optional | null | Logo URL (treated as an AFTS fileKey if not http) |
| `categoryIds` | String | Optional | null | Comma-separated category ID list; creation does not depend on categories |
| `serviceTel` | String | Optional | null | Customer service phone |
| `serviceMail` | String | Optional | null | Customer service email |
| `appDesc` | String | Optional | `Mini program under development; detailed introduction to be improved.` | Description |
| `sourceChannel` | String | Optional | `CLI` | Channel source tag |

```json
{"request":{
  "appName": "ChaYu Mini Program",
  "appEnglishName": "ChayuMiniApp",
  "appSlogan": "Tea culture community",
  "appDesc": "Community mini program for tea culture enthusiasts",
  "categoryIds": "12,13",
  "serviceTel": "0571-12345678",
  "serviceMail": "service@chayu.com",
  "appLogo": "https://oss.example.com/logo.png",
  "sourceChannel": "CLI"
}}
```

C acting on behalf of B creation (add `isvAppId`):

```json
{"request":{
  "appName": "Merchant Mini Program",
  "isvAppId": "2021000000000001",
  "sourceChannel": "CLI"
}}
```

---

## 2. configKeySign

`miniapprelease.configKeySign`

Already implemented in developerportal key signing; does not go through minicenter.

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `action` | String | **Required** | — | Must be `CREATE_CONFIRM_PAGE` (only supports the generate identity verification page step) |
| `appId` | String | **Required** | — | Mini program appId |
| `publicKey` | String | **Required** | — | RSA2 application public key (generated by the user with the official tool; the skill does not generate it) |
| `signType` | String | Optional | `RSA2` | Signature type |

Writing the key is completed automatically by the platform after scanning the identity verification page; there is no separate confirmation step. `keyConfirmToken` only appears in responses and is not consumed as an input parameter.

```json
{"request":{
  "appId": "2021000000000002",
  "action": "CREATE_CONFIRM_PAGE",
  "publicKey": "MIIBIjANBgkqhkiG9w0BAQEFAAOCAQ8AMIIBCgKCAQEA...",
  "signType": "RSA2"
}}
```

---

## 3. uploadBuild

`miniapprelease.uploadBuild` — **2 buildMode values** (CODE removed)

| Common field | Required | Default |
|---|---|---|
| `appId` | **Required** | — |
| `buildMode` | Optional | `SOURCE_AFTS` |
| `bundleId` | Optional | `com.alipay.alipaywallet` |
| `version` | **Required** | — |
| `isvAppId` | Optional | null |

### 3a. SOURCE_AFTS (default, ⭐ recommended)

| Field | Required |
|---|---|
| `packageUrl` | **Required** (AFTS fileKey, not an http URL) |

Server side: fileKey → `downloadFile` → zip→tar → pkgcore → `doBuildByCode`. macOS metadata is stripped automatically.

```json
{"request":{
  "appId": "2021000000000002",
  "buildMode": "SOURCE_AFTS",
  "packageUrl": "uOjcQbVtA7IAAAAAQDAAAAgAnLS4AAJr",
  "version": "1.0.0"
}}
```

### 3b. TEMPLATE (template instantiation, supported)

Template builds are supported end to end: a new version is built by instantiating from a template; by default, the Open Platform privacy management page URL is returned.

| Field | Required | Notes |
|---|---|---|
| `appId` | **Required** | Which mini program to instantiate into |
| `templateId` | **Required** | Which template to instantiate from |
| `templateVersion` | Optional (recommended) | Template version to use; if omitted, falls back to the "template has a published version" determination, and if none exists, `MINI_APP_PACKAGE_INFO_NOT_EXIST` |
| `version` | **Required** | New version number generated by instantiation (the target mini program's new version, not the template version) |
| `extJson` | Optional | Template extension parameters JSON (ext.json), processed by `buildExtJson` |
| `bundleId` | Optional | Client identifier, default `com.alipay.alipaywallet` (the underlying DTO field is lowercase `bundleid`; the facade converts it) |
| `isvAppId` | Required for C-on-behalf-of-B / hosted mode | Third-party auth: verifies whether the mini program is authorized to that third party; in self-built mode `skipAuthCheck` skips it |

```json
{"request":{
  "appId": "2021000000000002",
  "buildMode": "TEMPLATE",
  "templateId": "TPL_2021000000000001",
  "templateVersion": "1.2.0",
  "version": "1.0.0",
  "extJson": "{\"theme\":\"blue\"}"
}}
```

C acting on behalf of B (operator creates on behalf of the main account) adds `isvAppId`:

```json
{"request":{
  "appId": "2021000000000002",
  "buildMode": "TEMPLATE",
  "templateId": "TPL_2021000000000001",
  "version": "1.0.0",
  "isvAppId": "2021000000000001"
}}
```

### 3c. SOURCE (small-project fallback, base64 over RPC)

| Field | Required |
|---|---|
| `sourceZipBase64` | **Required** |

```json
{"request":{
  "appId": "2021000000000002",
  "buildMode": "SOURCE",
  "sourceZipBase64": "UEsDBAoAAAAAA...",
  "version": "1.0.0"
}}
```

### ~~CODE (removed)~~

CODE mode has been removed (bug Dima 2026092000119259666): fileKey is not an http URL → SSRF `PROTOCOL_NOT_ALLOWED`. Use `source_afts` instead.

---

## 4. queryBuildStatus

`miniapprelease.queryBuildStatus`

| Field | Required | Default | Notes |
|---|---|---|---|
| `appId` | **Required** | — | — |
| `packageId` | **Required** | — | Build package ID, taken from the `uploadBuild` response |
| `version` | **Required** | — | Version number at upload, taken from `uploadBuild`'s version; empty returns `CLI_PARAM_INVALID` |
| `bundleId` | Optional | null | — |

```json
{"request":{
  "appId": "2021000000000002",
  "version": "1.0.0",
  "packageId": "PKG_20260914_001"
}}
```

---

## 5. auditApply

`miniapprelease.auditApply`

| Field | Required | Default | Notes |
|---|---|---|---|
| `appId` | **Required** | — | — |
| `action` | Optional | `SUBMIT` | `SUBMIT` / `QUERY` / `CANCEL` / `WITHDRAW`; null or anything other than QUERY/CANCEL/WITHDRAW goes to SUBMIT |
| `version` | SUBMIT optional / QUERY optional / CANCEL/WITHDRAW required | For SUBMIT, empty → server queries the latest in-development version | Version number |
| `bundleId` | Optional | `com.alipay.alipaywallet` | — |
| `auditNote` | Optional | null | Submission remark / version description (consumed by SUBMIT only) |
| `auditParams` | Optional | null | Extra submission parameters JSON |
| `cancel` / `cancelReason` | **Deprecated** | — | Legacy fields; use action=CANCEL/WITHDRAW to withdraw/return; no longer consumed |

### 5a. SUBMIT (default, submit for review)

```json
{"request":{
  "appId": "2021000000000002",
  "action": "SUBMIT",
  "version": "1.0.0",
  "auditNote": "First version: menu browsing + ordering + self-pickup redemption"
}}
```

When version is omitted, the server automatically picks the latest in-development version:

```json
{"request":{
  "appId": "2021000000000002",
  "auditNote": "First-version submission for review"
}}
```

### 5b. QUERY (check review status)

```json
{"request":{
  "appId": "2021000000000002",
  "action": "QUERY"
}}
```

```json
{"request":{
  "appId": "2021000000000002",
  "action": "QUERY",
  "version": "1.0.0"
}}
```

### 5c. CANCEL (withdraw review)

```json
{"request":{
  "appId": "2021000000000002",
  "action": "CANCEL",
  "version": "1.0.0"
}}
```

Withdraws the version under review and returns AuditApplyResult(auditStatus=CANCELED). Not an irreversible operation; the skill gives a light-weight prompt.

### 5d. WITHDRAW (return to development)

```json
{"request":{
  "appId": "2021000000000002",
  "action": "WITHDRAW",
  "version": "1.0.0"
}}
```

Returns the version under review back to development and returns AuditApplyResult(auditStatus=WITHDRAWN).

---

## 6. publishOnline

`miniapprelease.publishOnline` — irreversible operation (`confirmToken` ignored, executed directly in one step)

| Field | Required | Default | Notes |
|---|---|---|---|
| `appId` | **Required** | — | — |
| `version` | **Required** | — | Must have passed review |
| `bundleId` | Optional | `com.alipay.alipaywallet` | — |
| `confirmToken` | **Ignored** | — | Field is kept but the server does not read it |

```json
{"request":{
  "appId": "2021000000000002",
  "version": "1.0.0"
}}
```

---

## 7. publishGray

`miniapprelease.publishGray` — irreversible operation (`confirmToken` ignored, executed directly in one step)

| Field | Required | Default | Notes |
|---|---|---|---|
| `appId` | **Required** | — | — |
| `version` | **Required** | — | Must have passed review |
| `cancel` | Optional | `false` | `true` = cancel gray release and return to the formal version; `false` = start/adjust gray release |
| `grayStrategy` | **Required** when `cancel=false`; nullable when `cancel=true` | — | Bare percentage such as `"10"` = 10%; or dimension prefix `p10`/`d20`/`a30` (user/device/appId); bare numbers are automatically normalized with the `p` prefix |
| `bundleId` | Optional | `com.alipay.alipaywallet` | — |
| `confirmToken` | **Ignored** | — | Explicitly cleared before minicenter forwarding |

### 7a. cancel=false (start/adjust gray release)

Bare percentage:

```json
{"request":{
  "appId": "2021000000000002",
  "version": "1.0.0",
  "cancel": false,
  "grayStrategy": "10"
}}
```

Dimension strategy (20% of devices):

```json
{"request":{
  "appId": "2021000000000002",
  "version": "1.0.0",
  "cancel": false,
  "grayStrategy": "d20"
}}
```

### 7b. cancel=true (cancel gray release)

```json
{"request":{
  "appId": "2021000000000002",
  "version": "1.0.0",
  "cancel": true
}}
```

---

## 8. manageExperience

`miniapprelease.manageExperience`

dev impl special case: the CREATE action has a 30s idempotency cache (same appId+version within 30s returns `status="BUILDING"` directly), RPC timeout 3s→6s.

| Field | Required | Default | Notes |
|---|---|---|---|
| `appId` | **Required** | — | — |
| `action` | **Required** | — | `CREATE` / `QUERY` / `CANCEL`; empty or unmatched → `CLI_PARAM_INVALID` |
| `version` | CREATE/CANCEL **Required** (downstream dependency) / QUERY nullable | For QUERY, empty automatically picks the latest version | When explicitly passed for QUERY, the passed version is used strictly, without querying for the latest version |
| `bundleId` | Optional | `com.alipay.alipaywallet` | — |

### 8a. CREATE

```json
{"request":{
  "appId": "2021000000000002",
  "action": "CREATE",
  "version": "1.0.0"
}}
```

### 8b. QUERY

```json
{"request":{
  "appId": "2021000000000002",
  "action": "QUERY"
}}
```

### 8c. CANCEL

```json
{"request":{
  "appId": "2021000000000002",
  "action": "CANCEL",
  "version": "1.0.0"
}}
```

---

## 9. managePrivacy

`miniapprelease.managePrivacy` — privacy policy management; APPLY returns the privacy management page link by default, CANCEL is supported

| Field | Required | Default | Notes |
|---|---|---|---|
| `appId` | **Required** | — | — |
| `action` | **Required** | — | `APPLY` / `QUERY` / `CANCEL` |
| `bundleId` | Optional | `com.alipay.alipaywallet` | Used by APPLY to build the Open Platform privacy management page URL |
| `storageLocation` / `replyCycle` etc. | Optional | — | Consumed in APPLY MCP mode (mcpMode=true); not consumed in URL mode (mcpMode=false) |

> The JSON returned by APPLY includes an `mcpMode` switch. `mcpMode=false` (default) → returns the privacy management page URL, which the skill renders for the user to operate in a browser; `mcpMode=true` → the CLI submits directly and returns a message. The skill reads mcpMode to branch. CANCEL/QUERY are not affected by the switch.

### 9a. APPLY

```json
{"request":{
  "appId": "2021000000000002",
  "action": "APPLY"
}}
```

Response (mcpMode=false, switch off):
```json
{"mcpMode":false,"url":"https://open.alipay.com/develop/privacy/mini/privacyManagement?appId=2021000000000002&bundleId=com.alipay.alipaywallet&edit=true&source=draft&usePrivacyType=template&from=","tips":"Please open the following link in a browser to complete the privacy policy configuration"}
```

Response (mcpMode=true, switch on):
```json
{"mcpMode":true,"message":"Privacy policy submitted"}
```

### 9b. QUERY (query online privacy version)

```json
{"request":{
  "appId": "2021000000000002",
  "action": "QUERY"
}}
```

### 9c. CANCEL (revoke privacy policy)

```json
{"request":{
  "appId": "2021000000000002",
  "action": "CANCEL"
}}
```

Revokes the active privacy policy and returns "Privacy policy revoked". It can be created again.

---

## 10. queryCategory

`miniapprelease.queryCategory`

| Field | Required | Default | Notes |
|---|---|---|---|
| `action` | Optional | `QUERY_TREE` | `QUERY_TREE` / `REQUIRE_QUERY` / `GET_EDIT_URL` |
| `appId` | Not used by QUERY_TREE / optional for REQUIRE_QUERY / **required** for GET_EDIT_URL | — | REQUIRE_QUERY: passed → query qualifications of selected categories; not passed → query selectable categories by `invokePid` |
| `invokePid` | Optional | — | Used by REQUIRE_QUERY to look up by invokePid when there is no appId |
| `filter` | Optional | `false` | true = return only categories the current PID can apply for (QUERY_TREE only) |
| `bundleId` | Optional | `com.alipay.alipaywallet` | Used by GET_EDIT_URL to build the Open Platform edit page URL |

### 10a. QUERY_TREE (default, query category tree)

```json
{"request":{
  "appId": "2021000000000002",
  "action": "QUERY_TREE",
  "filter": false
}}
```

### 10b. REQUIRE_QUERY (query category requirements / selectable categories)

With appId (query qualifications of selected categories):

```json
{"request":{
  "appId": "2021000000000002",
  "action": "REQUIRE_QUERY"
}}
```

Without appId (query selectable categories by invokePid):

```json
{"request":{
  "invokePid": "2088000000000001",
  "action": "REQUIRE_QUERY"
}}
```

### 10c. GET_EDIT_URL (returns the Open Platform category/basic info edit page URL; no longer guided by the skill since Phase 2)

```json
{"request":{
  "appId": "2021000000000002",
  "action": "GET_EDIT_URL"
}}
```

> Phase 2 de-paging: category setup / basic info changes go through `modifyBaseInfo` (with `categoryIds` stored directly), and the skill no longer calls GET_EDIT_URL to guide users to a page. This action is retained only for platform-side completeness and can still return the edit page URL.

---

## 11. modifyBaseInfo

`miniapprelease.modifyBaseInfo` — no action branching, modify only; use `queryMiniAppDetail` to query.

| Field | Required | Default | Notes |
|---|---|---|---|
| `appId` | **Required** | — | — |
| `appName` | Required when renaming | — | Rename limit is 2 times per calendar year; check the remaining count with `queryNameModifyCount` first |
| `appEnglishName` | Optional | null | — |
| `appSlogan` | Optional | null | — |
| `appLogo` | Optional | null | Logo URL (treated as AFTS fileKey if not http) |
| `categoryIds` | Optional | null | Comma-separated category ID list |
| `appDesc` | Optional | null | — |
| `serviceTel` | Optional | null | — |
| `serviceMail` | Optional | null | — |
| `incrementalUpdate` | Optional | `null` (false = full overwrite; true = fields not passed are filled from current details to prevent minicore from clearing them with a full overwrite) | — |

Incremental rename:

```json
{"request":{
  "appId": "2021000000000002",
  "appName": "ChaYu Mini Program New Name",
  "incrementalUpdate": true
}}
```

Full modification:

```json
{"request":{
  "appId": "2021000000000002",
  "appName": "ChaYu Mini Program",
  "appSlogan": "Tea culture community",
  "appDesc": "Community for tea culture enthusiasts",
  "categoryIds": "12,13",
  "serviceTel": "0571-12345678",
  "serviceMail": "service@chayu.com",
  "appLogo": "https://oss.example.com/logo.png",
  "incrementalUpdate": false
}}
```

---

## 12. queryVersionList

`miniapprelease.queryVersionList`

| Field | Required | Default | Notes |
|---|---|---|---|
| `appId` | **Required** | — | — |
| `action` | Optional | `LIST_QUERY` | `LIST_QUERY` / `DETAIL_QUERY` |
| `version` | **Required** for DETAIL_QUERY / optional for LIST_QUERY | — | DETAIL_QUERY: which version to query |
| `pageNo` | Optional for LIST_QUERY | `1` | null / <1 → `CLI_PARAM_INVALID` |
| `pageSize` | Optional for LIST_QUERY | `20` | null / <1 → `CLI_PARAM_INVALID` |
| `bundleId` | Optional | `com.alipay.alipaywallet` | — |

### 12a. LIST_QUERY (default, version list)

```json
{"request":{
  "appId": "2021000000000002",
  "action": "LIST_QUERY",
  "pageNo": 1,
  "pageSize": 20
}}
```

### 12b. DETAIL_QUERY (version details)

```json
{"request":{
  "appId": "2021000000000002",
  "action": "DETAIL_QUERY",
  "version": "1.0.0"
}}
```

---

## 13. queryNameModifyCount

`miniapprelease.queryNameModifyCount` — **input parameter is a bare `String appId`, no request object**

| Parameter | Required | Notes |
|---|---|---|
| `appId` | **Required** | Mini program appId |

The MCP fallback JSON uses a flat input parameter (**do not wrap it in a `{request:{...}}` envelope**):

```json
"2021000000000002"
```

---

## 14. manageSafeDomain

`miniapprelease.manageSafeDomain`

| Field | Required | Default | Notes |
|---|---|---|---|
| `appId` | **Required** | — | — |
| `action` | **Required** | — | `ADD` / `DELETE` / `QUERY` |
| `safeDomain` | **Required** for ADD/DELETE / nullable for QUERY | — | Domain, e.g. `api.example.com` |

### 14a. ADD

```json
{"request":{
  "appId": "2021000000000002",
  "action": "ADD",
  "safeDomain": "api.chayu-moment.com"
}}
```

### 14b. DELETE

```json
{"request":{
  "appId": "2021000000000002",
  "action": "DELETE",
  "safeDomain": "api.chayu-moment.com"
}}
```

### 14c. QUERY

```json
{"request":{
  "appId": "2021000000000002",
  "action": "QUERY"
}}
```

---

## 15. deleteMiniApp

`miniapprelease.deleteMiniApp` — irreversible operation; actual deletion

| Field | Required | Default | Notes |
|---|---|---|---|
| `appId` | **Required** | — | — |
| `confirmToken` | **Ignored** | — | Field is kept but the server does not read it |

**Current behavior**: actually deletes the mini program instance.
PreCheck constraints (PreCheckOrchestrator.preCheckDeleteMiniApp): already published online → `CLI_STATE_CONFLICT` "Please take it offline first"; experience version exists → `CLI_STATE_CONFLICT` "Please cancel the experience version first"; type/existence checks.

```json
{"request":{
  "appId": "2021000000000002"
}}
```

---

## 16. offlineVersion

`miniapprelease.offlineVersion` — irreversible operation (`confirmToken` ignored)

| Field | Required | Default | Notes |
|---|---|---|---|
| `appId` | **Required** | — | — |
| `version` | **Required** | — | Version number to take offline |
| `bundleId` | Optional | `com.alipay.alipaywallet` | — |
| `confirmToken` | **Ignored** | — | — |

```json
{"request":{
  "appId": "2021000000000002",
  "version": "1.0.0"
}}
```

---

## 17. rollbackVersion

`miniapprelease.rollbackVersion` — irreversible operation (`confirmToken` ignored); **reuses `OfflineVersionRequest`** (shares the DTO with offlineVersion)

| Field | Required | Default | Notes |
|---|---|---|---|
| `appId` | **Required** | — | — |
| `version` | **Required** | — | **Currently published online version number** (RELEASE state), not the rollback target version; the server uses it to look up that version and internally finds the previous offline version to perform the rollback switch; passing a non-RELEASE version yields `CAN_NOT_ROLLBACK_WITHOUT_ONLINE` |
| `bundleId` | Optional | `com.alipay.alipaywallet` | — |
| `confirmToken` | **Ignored** | — | — |

> ⚠️ Before calling, the skill must first run `version ls` to get the current RELEASE version number for the input parameter; the rollback target is chosen by the user from offline versions (the skill displays them and asks), but the `version` parameter is the **current online version number**, not the target version number.

```json
{"request":{
  "appId": "2021000000000002",
  "version": "1.0.0"
}}
```

---

## 18. queryMiniAppList

`miniapprelease.queryMiniAppList`

dev impl special case: `request == null` does not raise an error and defaults to `new QueryMiniAppListRequest()` (pageNo=1/pageSize=20), because the MCP gateway maps empty input parameters to null.

| Field | Required | Default | Notes |
|---|---|---|---|
| `appName` | Optional | null | Fuzzy name match (case-insensitive) |
| `appId` | Optional | null | Exact filter |
| `appStatus` | Optional | null | Status filter, e.g. `ONLINE` / `DEVELOPING` |
| `pageNo` | Optional | `1` | — |
| `pageSize` | Optional | `20` | — |

```json
{"request":{
  "appName": "tea",
  "pageNo": 1,
  "pageSize": 20,
  "appStatus": "ONLINE"
}}
```

---

## 19. queryMiniAppDetail

`miniapprelease.queryMiniAppDetail`

| Field | Required | Default | Notes |
|---|---|---|---|
| `appId` | **Required** | — | — |
| `bundleId` | Optional | `com.alipay.alipaywallet` | — |
| `includeBasicInfo` | Optional | `true` | Basic info |
| `includeVersions` | Optional | `true` | Version list |
| `includePrivacyStatus` | Optional | `true` | Privacy status |
| `includeExperience` | Optional | `false` | Experience version status |
| `includeSafeDomain` | Optional | `true` | Domain whitelist |
| `includeSecurityKeys` | Optional | `false` | Key info (populated only when true is passed) |
| `includeServiceConfig` | Optional | `false` | Service configuration (populated only when true is passed; includes gatewayUrl/encryptType/openidEnabled/msgSubscriptionList) |
| `versionLimit` | Optional | `5` | Maximum number of entries returned in the version list |

Full query:

```json
{"request":{
  "appId": "2021000000000002",
  "includeBasicInfo": true,
  "includeVersions": true,
  "includePrivacyStatus": true,
  "includeExperience": true,
  "includeSafeDomain": true,
  "versionLimit": 10
}}
```

Lightweight query (basic info only):

```json
{"request":{
  "appId": "2021000000000002",
  "includeBasicInfo": true,
  "includeVersions": false,
  "includePrivacyStatus": false,
  "includeSafeDomain": false
}}
```

---

## 20. icpSubmit

`miniapprelease.icpSubmit` — ICP filing submission. The returned JSON includes an `mcpMode` switch; mcpMode=false returns the ICP filing page URL (the user fills it manually in a browser); mcpMode=true uses CLI structured submission (not yet integrated).

| Field | Required | Default | Notes |
|---|---|---|---|
| `appId` | **Required** | — | Which mini program |
| `entityType` | Optional | null | Entity type (consumed in MCP mode) |
| `legalPersonName` / `legalPersonIdCard` / `legalPersonPhone` | Optional | null | Responsible person info (consumed in MCP mode) |
| `mainCategory` | Optional | null | Main category (consumed in MCP mode) |
| `provinceId` | Optional | null | Province (consumed in MCP mode) |

Response (mcpMode=false, switch off):
```json
{"mcpMode":false,"url":"https://open.alipay.com/platform/portal/icp.htm?appId=2021000000000002","tips":"Please open the following link in a browser to submit the ICP filing materials (uploading materials + face verification + MIIT SMS verification required)"}
```

Response (mcpMode=true, switch on):
```json
{"mcpMode":true,"message":"MCP structured ICP filing submission is not yet integrated; please file manually in the Open Platform admin console first"}
```

```json
{"request":{
  "appId": "2021000000000002"
}}
```

---

## 21. icpStatus

`miniapprelease.icpStatus` — query the mini program's ICP filing status.

| Field | Required | Notes |
|---|---|---|
| `appId` | **Required** | Which mini program |

```json
{"request":{
  "appId": "2021000000000002"
}}
```

Returns: ICP filing status JSON. Main fields:
- `registrationStatus`: ICP filing status (`INITIAL` = not filed / `AUDITING` = under review / `SUCCESS` = approved / `FAIL` = review failed, etc.); **the skill uses this field as the primary basis for judging filing progress**
- `registrationSubStatus`: description of the regulatory review stage (may be empty or "Regulatory review stage not yet reached"; **auxiliary reference only, may be inconsistent with registrationStatus, and should not be used alone for judgment**)
- `mittResultCode`/`mittResultMsg`: MIIT filing result description (may be empty)
- `registrationTighten`: whether restricted (restricted due to not being filed → publishing online is restricted)

---

## 22. icpRevoke

`miniapprelease.icpRevoke` — revoke the ICP filing application, irreversible operation (the skill first asks for "yes" via a friendly prompt, then executes).

| Field | Required | Notes |
|---|---|---|
| `appId` | **Required** | Which mini program |

```json
{"request":{
  "appId": "2021000000000002"
}}
```

Returns: revocation succeeded.

---

## 23. deleteVersion

`miniapprelease.deleteVersion` — delete an in-development version, irreversible operation (the skill first asks for "yes" via a friendly prompt, then executes).

| Field | Required | Default | Notes |
|---|---|---|---|
| `appId` | **Required** | — | Which mini program |
| `version` | **Required** | — | In-development version number to delete |
| `bundleId` | Optional | `com.alipay.alipaywallet` | Client identifier |

```json
{"request":{
  "appId": "2021000000000002",
  "version": "1.0.0"
}}
```

Returns: deletion succeeded.

---

## 24. queryPluginList

`miniapprelease.queryPluginList` — query the list of plugins the current mini program has subscribed to.

| Field | Required | Notes |
|---|---|---|
| `appId` | **Required** | Which mini program |

```json
{"request":{
  "appId": "2021000000000002"
}}
```

Returns: subscribed plugin list JSON; returns `[]` if there are no plugins.

---

## 25. queryCallableProducts

`miniapprelease.queryCallableProducts` — query the list of products/capabilities the current mini program can call, supporting category filtering + pagination.

| Field | Required | Default | Notes |
|---|---|---|---|
| `appId` | **Required** | — | Which mini program |
| `category` | Optional | null | Category filter |
| `pageNo` | Optional | `1` | Page number, starting from 1 |
| `pageSize` | Optional | `20` | Items per page |

```json
{"request":{
  "appId": "2021000000000002",
  "category": "Payment",
  "pageNo": 1,
  "pageSize": 20
}}
```

Returns: callable product list JSON; returns `[]` if empty.

---

## 26. memberInvite

`miniapprelease.memberInvite` — invite mini program members (developer member / experience member / app administrator / data viewer / custom gray member). Requires app owner/MANAGER/APP_MANAGER/DEVELOPER permission; after the invite is sent, the invitee must confirm in the Alipay App (★human-only).

| Field | Required | Notes |
|---|---|---|
| `appId` | **Required** | Which mini program |
| `inviteLogonId` | **Required** | Alipay login account of the invitee (email/phone) |
| `memberType` | **Required** | Member role: `DEVELOPER` (developer member) / `EXPERIENCER` (experience member) / `MANAGER` (app administrator) / `DATA_VIEWER` (data viewer) / `CUSTOM_GRAY_MEMBER` (custom gray member) |

Authorization: must be performed by the app owner account; non-owner accounts receive an authentication failure.

```json
{"request":{
  "appId": "2021000000000002",
  "inviteLogonId": "dev@alipay.com",
  "memberType": "DEVELOPER"
}}
```

Returns: on success, "Member invitation sent; awaiting confirmation by the invitee in the Alipay App"; on failure, the reason.

---

## 27. memberRemove

`miniapprelease.memberRemove` — remove mini program members (developer / experience / app administrator, etc.). Allowed for four roles: app owner/MANAGER/APP_MANAGER/DEVELOPER.

| Field | Required | Notes |
|---|---|---|
| `appId` | **Required** | Which mini program |
| `userId` | **Required** | User ID of the member to remove (from member list results, not a login account) |
| `memberType` | **Required** | Member role (values same as memberInvite) |

Authorization same as memberInvite.

```json
{"request":{
  "appId": "2021000000000002",
  "userId": "2088000000000001",
  "memberType": "DEVELOPER"
}}
```

Returns: on success, "Member removed".

---

## 28. memberList

`miniapprelease.memberList` — query the list of mini program members for a specified role (from the app owner account's perspective).

| Field | Required | Notes |
|---|---|---|
| `appId` | **Required** | Which mini program |
| `memberType` | **Required** | Member role to query (values same as memberInvite) |

Authorization same as memberInvite.

```json
{"request":{
  "appId": "2021000000000002",
  "memberType": "DEVELOPER"
}}
```

Returns: member list JSON, with elements containing userId/logonId/nickName/portrait/status/gmtJoin/gmtInvite/role; returns `[]` if there are no members.

---

## 29. pluginSubscribe

`miniapprelease.pluginSubscribe` — subscribe to or enable a plugin (idempotent: adds and enables when no usage relation exists; updates status and expiry date when one exists).

| Field | Required | Notes |
|---|---|---|
| `appId` | **Required** | Which mini program |
| `pluginId` | **Required** | Plugin ID to subscribe to/enable |
| `pluginVersion` | **Required** | Target plugin version number for the subscription |
| `pluginDeployVersion` | Optional | Uses the plugin's default deployment version if omitted |
| `sourceFrom` | Optional | Client source identifier (CLI / Open Platform site / service marketplace); defaults to store mini program if omitted |
| `runModeType` | Optional | Run mode type (online / integration debug); uses the default if omitted |
| `orderChannel` | Optional | Channel source tracking code |
| `gmtActive` | Optional | Activation effective time, format yyyy-MM-dd HH:mm:ss |
| `gmtInvalid` | Optional | Expiry time, format yyyy-MM-dd HH:mm:ss |

```json
{"request":{
  "appId": "2021000000000002",
  "pluginId": "PLUGIN_X",
  "pluginVersion": "1.0"
}}
```

Returns: on success, "Plugin subscribed/enabled"; on failure, the reason.

---

## Appendix: Summary Table of Irreversible Operations

| Method | Two-step | Execution |
|---|---|---|
| `publishOnline` | No | Publish online immediately |
| `publishGray` | No | Start gray release immediately |
| `offlineVersion` | No | Take offline immediately (irreversible) |
| `rollbackVersion` | No | Roll back immediately |
| `deleteMiniApp` | No | Delete mini program immediately (irreversible) |
| `deleteVersion` | No | Delete the in-development version immediately |
| `icpRevoke` | No | Revoke the ICP filing immediately |

All of the above operations are single-step and irreversible; the skill's friendly-prompt layer confirms with the user before calling them.
