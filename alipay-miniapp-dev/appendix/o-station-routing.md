# Dual-Mode Skill Handling for Privacy / ICP Filing Switches

This appendix describes the **dual-mode** handling logic for the two configuration types `privacy create` and `icp submit`: a server-side DRM switch controls whether to go through URL page interaction or direct CLI submission, and the tool returns JSON containing an `mcpMode` field for the skill to branch on.

## Switch Description

| Tool | DRM switch field | false (default, off) | true (on) |
|---|---|---|---|
| `privacy create` (managePrivacy APPLY) | `cliPrivacyApplyMcpMode` | Returns the privacy management page URL, user operates in the browser | CLI submits the privacy policy directly (implemented) |
| `icp submit` (icpSubmit) | `cliIcpSubmitMcpMode` | Returns the ICP filing page URL, user operates in the browser | CLI submits the ICP filing in structured form (not yet integrated in phase 3, returns a prompt) |

> CANCEL / QUERY / icpStatus / icpRevoke are not affected by the switch and always go through CLI direct query/operation.

## tool return format

Both tools return a JSON string containing an `mcpMode` field:

**Switch off (mcpMode=false)**:
```json
{"mcpMode":false,"url":"https://open.alipay.com/...","tips":"Please open the following link in your browser to complete..."}
```
The skill renders `url` + `tips` to the user, human-only, and waits for the browser completion.

**Switch on (mcpMode=true)**:
```json
{"mcpMode":true,"message":"Privacy policy has been submitted"}
```
The skill reads `message` and advances the main flow directly, with no manual browser operation needed.

## skill handling logic

After the skill calls `privacy create` or `icp submit`:
1. Parse the returned JSON
2. Read the `mcpMode` field
3. `false` -> render URL + tips to the user (human-only), wait for the user to finish in the browser, then continue
4. `true` -> read message and advance directly to the next step

The skill is unaware of the DRM switch configuration; it only reads the `mcpMode` returned by the tool to branch.

## URL templates (for reference only; actually returned by the tool)

### Privacy management page
```
https://open.alipay.com/develop/privacy/mini/privacyManagement?appId={appId}&bundleId={bundleId}&edit=true&source=draft&usePrivacyType=template&from=
```

### ICP filing page
```
https://open.alipay.com/platform/portal/icp.htm?appId={appId}
```

## skill prompt wording

### Privacy creation (mcpMode=false)

```
Generating privacy policy agreement configuration link...
Please open the following link in your browser to complete the privacy policy configuration:
   {URL}
   Entity type: Sole proprietorship (individual business)
   We recommend using the official template to tick and generate; fill in the collected personal information based on actual business needs
After completing the configuration, the skill can continue calling `alipay-cli miniapp privacy get` to query the effective version
```

### ICP filing submission (mcpMode=false)

```
Generating ICP filing page link...
Please open the following link in your browser to submit the ICP filing materials:
   {URL}
   Must upload entity materials + face verification + MIIT SMS verification
After completing the ICP filing, the skill can continue calling `alipay-cli miniapp icp status` to query the ICP filing status
```

### When the switch is on (mcpMode=true)

The skill directly reads the `message` field and informs the user of the result in natural language, with no need to render a URL or wait for browser operations.
