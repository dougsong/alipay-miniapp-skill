# Dangerous Operation Secondary Confirmation (Friendly Confirmation Prompt Wording)

This appendix defines the secondary-confirmation yes flow and business pre-check validation for 4 categories of dangerous operations. The skill is the active driver of the dangerous-operation flow: the skill explains the impact to the user via a friendly confirmation prompt and asks yes/no (not a terminal shell prompt); after the user answers yes, the skill makes a **single call** to the CLI/MCP tool and the server **executes directly and persists** — **no confirmToken two-step round trip**.

> Secondary confirmation is handled by the **skill natural-language layer**: the skill asks "Are you sure you want to proceed?", and after the user answers yes the skill executes in one call; the server no longer generates/validates confirmToken, and the returned `DangerousOpConfirmResult.confirmRequired` is always false (execution completed), with failures passing through the business error code. This is consistent with "calling `mcp call` directly, where the human typing the command is itself the confirmation" — the CLI/MCP channel no longer has a server-side token loop.

## Applicability Boundary (Important)

Secondary confirmation **only takes effect within skill-driven flows** — that is, when the skill actively invokes CLI/MCP tools in the AI assistant main loop, the skill explains the impact via a friendly confirmation prompt and asks yes/no before executing the dangerous operation; after the user answers yes the skill makes a single call, and the server facade executes directly and persists in a single step (no confirmToken two-step round trip).

**Scenarios outside skill-driven flows have no secondary confirmation**:

- If the user/developer manually types `alipay-cli miniapp <dangerous command>` or `alipay-cli mcp call miniapprelease.<dangerous method> --data '...'` directly in the shell (bypassing the skill), secondary confirmation is **not triggered**, and the dangerous operation executes directly, **at the caller's own risk**.
- If a secondary prompt is also needed for manual shell typing, an interactive confirmation prompt (e.g. `rm -i` style) should be added at the **alipay-cli tool layer** for dangerous methods; that is a capability of the alipay-cli tool and is **out of scope for this skill / the server facade**.

**Conclusion**: the facade has no confirmToken two-step and executes directly in a single step (`DangerousOpConfirmer` is deprecated, the `confirmToken` input field is retained but ignored, and `DangerousOpConfirmResult.confirmRequired` is always false); the secondary-confirmation responsibility lies in the skill's language layer, **and only takes effect in skill-driven scenarios**. The skill must actively guide users: "For dangerous operations, please proceed inside the AI assistant via the skill; do not copy commands and type them manually, bypassing the skill."

---

## Dangerous Operation List (8 scenarios after phase-2 completion)

| # | CLI Command | Business Scenario | Key Impact |
|---|---|---|---|
| 1 | `publish online --version` | Full publish online | Accessible to all users |
| 2 | `publish gray --version --ratio` | Gray release publish | Ratio ≤ 50, increase only, never decrease |
| 3 | `publish gray cancel` | Cancel gray release | Gray version rolled back |
| 4 | `version offline` | Take version offline | Cannot be recovered |
| 5 | `version rollback` | Version rollback | Online version switches to the previous version |
| 6 | `version delete --version` | Delete development version | In-development version build is lost |
| 7 | `app delete` | Delete mini program instance | Instance deletion cannot be recovered; must take offline + cancel experience version first |
| 8 | `icp revoke` | ICP filing revocation | ICP filing review application revoked, must resubmit |
> Note: gray release publish and cancel gray release are two CLI command variants of the same management action (`publish gray` vs `publish gray cancel`); the 8 scenarios above correspond to 8 CLI command variants. Cancel review (`audit cancel`) / withdraw to development (`audit withdraw`) / revoke privacy policy (`privacy cancel`) are reversible operations; the skill only gives a lightweight friendly prompt, and they are not included in this list.

> Deleting a mini program (`app delete`) is a real deletion and is included in the yes-confirmation list above as category 7.

## Secondary Confirmation Yes Flow

```mermaid
sequenceDiagram
    participant User as User
    participant Skill as Skill
    participant Svc as Server

    Skill-->>User: Ask with a friendly confirmation prompt "operationDesc target version/impact, are you sure you want to proceed?"
    alt User answers yes
        User->>Skill: yes
        Skill->>Svc: Single call of the dangerous command (no confirmToken)
        Svc-->>Skill: Operation result (success / business error)
        Skill-->>User: ✅ Operation succeeded / ❌ Business error (error code passed through)
    else User answers anything other than yes / timeout
        Skill-->>User: Not executed for now (skill waits for further user instruction)
    end
```

## Prompt Template (Unified)

Before executing a dangerous command, the skill explains to the user using the following friendly confirmation prompt template and asks (**ask before calling**; do not call without a yes):

```
Friendly confirmation prompt:{operationDesc}
   Target version:{version}
   Operation impact:{impactDesc}
Are you sure you want to proceed? (Please reply yes or no)
```

- User answers `yes`: skill makes a single call to the CLI command, and the server executes directly
- User answers otherwise or times out: skill does not call the CLI for now (waits for further user instruction)

## Dedicated Confirmation Template for Deleting a Mini Program (app delete)

Deleting a mini program (`app delete`) has the highest risk level; before calling, the skill **must** display the following dedicated confirmation text in full and must not abbreviate it to the unified template:

```
Are you sure you want to delete this mini program?
The mini program cannot be recovered after deletion
You need to pay attention to the following:
    1. You can no longer view or operate this mini program on the Open Platform
    2. The mini program name will be released immediately
    3. If the mini program has completed ICP filing, after creating a new mini program with the same name, you need to cancel the original ICP filing record and file again.
    4. If the mini program is linked to an Al Open Platform agent, the link will be automatically removed after deletion
I have read and understand the risks after deleting the mini program
Are you sure you want to proceed? (Please reply yes or no)
```

- The skill checks the 2 business pre-conditions in order (`app delete` requires not published online + no experience version, see the table below); if not met, first guide the user to take offline / cancel the experience version, and do not delete directly
- The user must reply `yes` to execute; if they answer otherwise / time out / reply only with something like "just delete it" that is not an explicit yes, the skill does not execute for now and confirms again

## Business Pre-Check Validation

The server performs state-machine pre-check validation at execution time; on failure it returns the business error directly (the skill passes it through to the user after receiving it):

| Command | Precondition |
|---|---|
| `publish online` | Current state must be review approved or in gray release; if not ICP-filed, goes through restricted publishing (50 users/day, CLI has enabled permitRegistrationLimitRelease) |
| `publish gray` | No version currently in gray release; gray ratio ≤ 50 and increase only, never decrease |
| `publish gray cancel` | Currently in gray release; allowed without ICP filing (cancellation is not publishing, permitRegistrationLimitRelease already enabled) |
| `version offline` | Current state must be published online or in gray release (taking offline cannot be recovered) |
| `version rollback` | Currently must be published online, and a rollback-able previous version must exist |
| `version delete` | Version must be in development state |
| `app delete` | Must not be published online (already online → take offline first), no experience version (experience version exists → cancel the experience version first) |
| `icp revoke` | Must have an ICP filing review application in progress |

## skill tool output examples

### Gray release publish (env9)

```
> alipay-cli miniapp publish gray --version 1.0.0 --ratio 10

Friendly confirmation prompt:Gray release publish
   Target version:1.0.0
   Gray ratio:10% (increase only, cap 50%)
   Operation impact:10% of users can access this version
[skill friendly confirmation prompt explains the impact; after the user answers yes the skill executes once]
⏳ Executing gray release publish…
✅ Gray release publish succeeded
   Version:1.0.0  Gray ratio:10%  Status:In gray release
```

### Full publish online (env9)

```
> alipay-cli miniapp publish online --version 1.0.0

Friendly confirmation prompt:Full publish online
   Target version:1.0.0
   Operation impact:Accessible to all users
[skill friendly confirmation prompt explains the impact; after the user answers yes the skill executes once]
⏳ Executing full publish online…
✅ Full publish online succeeded 🎉
   Version:1.0.0  Status:Online
```

### Version rollback (env10)

```
> alipay-cli miniapp version rollback

⏳ Querying rollback-able versions…
   Current version:1.0.0 (published online) → Can roll back to:0.9.2

Friendly confirmation prompt:Rollback
   Current version:1.0.0 → Target version:0.9.2
   Operation impact:The online version will switch to the previous version
[skill friendly confirmation prompt explains the impact; after the user answers yes the skill executes once]
⏳ Executing rollback…
✅ Rollback succeeded
   Online version:0.9.2
```
