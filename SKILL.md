# UniApp Vue3 to HarmonyOS ArkWeb Migration Skill

Use this skill when a user asks to migrate, evaluate, debug, or plan a migration from UniApp Vue3 / mini program / H5 to HarmonyOS, especially when ArkWeb, WebView, ArkTS bridge, network request failure, certificates, domain allowlists, file export, Bluetooth, scanning, or other device capabilities are involved.

## Goals

Help the user produce a practical migration path that:

- Reuses existing UniApp Vue3 business logic where safe.
- Uses ArkWeb as the first-stage cross-platform carrier when speed matters.
- Separates Web business logic from platform-specific capabilities.
- Identifies which features must become ArkTS native modules.
- Debugs `request fail`, timeout, certificate, domain, basePath, and proxy problems systematically.
- Produces concrete migration artifacts instead of only conceptual advice.

## Default Strategy

Prefer a phased migration:

1. Audit current UniApp/Vue3 code and platform APIs.
2. Extract pure business logic into reusable modules.
3. Build or prepare H5 output.
4. Load H5 inside HarmonyOS ArkWeb.
5. Add diagnostics: current URL, version, request test, console forwarding, bridge logs.
6. Move device capabilities into ArkTS modules exposed through a bridge.
7. Gradually replace high-value Web screens with ArkUI where justified.

Do not recommend a full native rewrite unless the app is dominated by native-only capabilities or performance-sensitive interaction.

## Required Audit

Before giving implementation steps, classify features into this table:

| Feature | Current implementation | H5 reusable | ArkWeb reusable | Needs ArkTS native | Notes |
| --- | --- | --- | --- | --- | --- |

Typical categories:

- Pages and routing
- State management
- Network request
- Auth/token storage
- File import/export
- Clipboard/share
- Camera/scan code
- Bluetooth/NFC/location
- Push/background tasks
- Permissions
- Build/release pipeline

## ArkWeb Architecture Guidance

Recommend this boundary:

```text
Vue3 H5 business layer
  -> Web adapter layer
  -> ArkWeb container
  -> ArkTS native capability layer
```

The Web layer should own:

- UI
- form state
- list rendering
- data parsing
- payload building
- CSV/JSON generation

The ArkTS layer should own:

- permissions
- Bluetooth/NearLink/scanning/camera permission/location
- local rawfile resource loading through ArkWeb when packaging H5
- native file picker/save/share only when the app needs complex user-visible file output
- app lifecycle integration
- secure native storage if needed

## Bridge Contract

When bridge is needed, require a small explicit protocol:

```ts
type BridgeRequest = {
  id: string
  action: string
  payload?: unknown
}

type BridgeResponse = {
  id: string
  ok: boolean
  data?: unknown
  error?: {
    code: string
    message: string
    detail?: unknown
  }
}
```

Encourage idempotent actions and visible logs for every bridge request/response.

## Network Debug Procedure

For `request fail`, never assume backend code is wrong. Check in order:

1. Is the actual URL correct, including IP/domain, port, protocol, and path?
2. Does `curl -i` from a normal network reach the public URL?
3. Does `curl -i` on the server reach `127.0.0.1:<port>`?
4. Does Nginx/Baota reverse proxy preserve required basePath?
5. Does the route support the request method?
6. Does the server return 401/400/404/405 instead of timing out?
7. Are HTTP/HTTPS, certificate, and domain allowlist requirements satisfied?
8. Does HarmonyOS have network permission configured?

Interpretation:

- 401: network path works; auth/token issue.
- 400: network path works; request payload issue.
- 404: path/basePath/proxy issue.
- 405: method issue.
- timeout: port/security group/Nginx/process/IP issue.
- immediate request fail: client permission/cert/protocol/domain/URL issue.

## Migration Output

When asked for a migration plan, produce:

- Architecture recommendation
- Feature classification table
- Risk list
- First-phase task breakdown
- Native bridge candidates
- Debug checklist
- Release checklist

When asked to implement in a repo:

- Read code before editing.
- Preserve existing project conventions.
- Add adapters instead of scattering platform conditionals.
- Add diagnostics before complex native bridge work.
- Add fallback export paths for data-heavy workflows.

## Common Implementation Recommendations

- Keep API URLs in one config module.
- Add a "test connection" UI for field tools.
- Show server response messages, not only generic request failure.
- Add CSV/JSON manual export fallback before online upload is stable.
- Use hash routing for first ArkWeb local H5 builds unless history fallback is fully controlled.
- Keep sensitive tokens out of source code; support local input/storage and server-side rotation.
- Prefer HTTPS for production.
- Verify certificate SAN covers the exact domain used by the app.

## What Not To Do

- Do not claim UniApp mini program APIs map directly to HarmonyOS APIs.
- Do not recommend disabling security checks for production.
- Do not hide network diagnostics behind generic error messages.
- Do not keep Bluetooth, NearLink, or production scan logic purely inside H5 when HarmonyOS native capability is required; evaluate file picker/save/share separately because simple H5/resource-loading cases may work in ArkWeb.
- Do not assume a public IP is reachable because a cloud firewall rule exists; verify Nginx and local processes too.

## Final Answer Style

Use clear Chinese technical prose when the user speaks Chinese. Prefer actionable checklists, tables, and command examples. Hide business-specific identifiers unless the user explicitly asks to keep them.
