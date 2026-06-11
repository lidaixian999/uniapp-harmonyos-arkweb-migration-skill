---
name: uniapp-harmonyos-arkweb-migration
description: Migrate UniApp Vue3 or H5 mini program projects to HarmonyOS ArkWeb apps. Use for H5 packaging, ArkWeb rawfile loading, WebMessagePort bridge contracts, BLE/NearLink/ScanKit native capability adaptation, file export boundaries, and migration planning.
---

# UniApp Vue3 to HarmonyOS ArkWeb Migration Skill

Use this skill when a user asks to migrate, evaluate, debug, or plan a migration from UniApp Vue3 / mini program / H5 to HarmonyOS, especially when ArkWeb, WebView, ArkTS bridge, H5 resource loading, file export boundaries, Bluetooth, NearLink, scanning, camera permissions, or other native device capabilities are involved.

## Goals

Help the user produce a practical migration path that:

- Reuses existing UniApp Vue3 business logic where safe.
- Uses ArkWeb as the first-stage cross-platform carrier when speed matters.
- Separates Web business logic from platform-specific capabilities.
- Identifies which features must become ArkTS native modules.
- Produces concrete migration artifacts instead of only conceptual advice.

## Default Strategy

Prefer a phased migration:

1. Audit current UniApp/Vue3 code and platform APIs.
2. Extract pure business logic into reusable modules.
3. Build or prepare H5 output.
4. Load H5 inside HarmonyOS ArkWeb.
5. Add diagnostics: current URL, H5 version, console forwarding, bridge lifecycle logs.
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
- Request adapter, if the app has API calls
- Local or secure storage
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

## Migration Output

When asked for a migration plan, produce:

- Architecture recommendation
- Feature classification table
- Risk list
- First-phase task breakdown
- Native bridge candidates
- ArkWeb container checklist
- Release checklist

When asked to implement in a repo:

- Read code before editing.
- Preserve existing project conventions.
- Add adapters instead of scattering platform conditionals.
- Add diagnostics before complex native bridge work.
- Add fallback export paths for data-heavy workflows.

## Common Implementation Recommendations

- Use hash routing for first ArkWeb local H5 builds unless history fallback is fully controlled.
- Use a stable virtual origin for local H5, and map it to rawfile resources in ArkWeb.
- Keep bridge actions small, explicit, and versionable.
- Keep BLE/NearLink/ScanKit protocol details out of page components.
- Add CSV/JSON manual export fallback only when the workflow depends on user-visible data export.

## What Not To Do

- Do not claim UniApp mini program APIs map directly to HarmonyOS APIs.
- Do not keep Bluetooth, NearLink, or production scan logic purely inside H5 when HarmonyOS native capability is required; evaluate file picker/save/share separately because simple H5/resource-loading cases may work in ArkWeb.
- Do not turn backend deployment troubleshooting into the core migration workflow.

## Final Answer Style

Use clear Chinese technical prose when the user speaks Chinese. Prefer actionable checklists, tables, and command examples. Hide business-specific identifiers unless the user explicitly asks to keep them.
