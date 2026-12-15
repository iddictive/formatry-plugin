---
name: formatry-api
description: Create and edit Formatry ads, Brand Kits, Brand Pack objects, App Store screenshots, Image Flow graphs and editor scenes. Plan campaigns and prepare private SuperSMM drafts.
---

# Formatry API

Use the bundled hosted `formatry-api` MCP tools for Formatry previews and saved Studio creative workflows. Local stdio is a developer-only opt-in and is not the plugin default.

## Working across apps

Use the named tools exposed by the connected workspace. If a new permission is missing, reconnect for that permission. Never treat a missing grant or pilot restriction as a missing object.
- Brand: list and read the selected kit before changing it. Patch at its exact updatedAt. Preview the chosen Brand Pack scene and retain the receipt for its quote.
- Image Flow: read the editable document before replacing it. A quote is not a run. Confirm only the exact approved costs. Read the pinned run's results and use the returned asset ID for Studio or a download.
- App Store Pack: start or open the storyboard, import real captures, edit at the returned revision and preview before quoting.
- Loopmaker, Mockup Lens and Moootion: use the native scene tools, not the older Bloop schema. Save with library asset IDs and read the same revision back. A scene link is not a video or capture.
- SuperSMM and Ads: read the calendar or campaign first. Save a private draft or local plan and read it back. Never schedule, publish, submit to a provider or change a budget on a drafting request.

## Workflow

### 1. Connection and Authentication
Call `formatry_connection_status` only when account or authentication context is unknown or an operation returns 401. If authentication is missing, start native OAuth sign-in (`codex mcp login formatry-api` in Codex). Keep identity verification and terms/permission choices in the connection window; never ask for passwords or codes in chat. Only mention a scoped key at `/studio/settings/developer` when the user explicitly chose manual API-key configuration; never ask them to paste the secret.

### 2. Standalone Previews
When the user asks for a preview without an existing creative, call `formatry_create_preview` directly with a stable `idempotencyKey` and a supported `sizeId`. For example, `sizeId: "square-1080"` selects a 1080×1080 canvas; `square` is not a valid id. A custom format needs matching `sizeId` and `customSize.id` (such as `custom-1080x1080`) plus numeric width/height, not dimensions alone. Use the tool schema for other supported formats. Do not make preparatory balance, quota, or asset listing calls: the preview endpoint enforces rate limits and quota internally and returns quota metadata in its response. Inspect `formatry_get_preview_quota` only when the user explicitly asks about preview limits, when planning large batch previews, or upon receiving `429 PREVIEW_QUOTA_EXCEEDED` / `PREVIEW_RATE_LIMITED`.

Use `copy.headline` for the main text, `copy.subtitle` for supporting text, `copy.cta` for the action and `copy.descriptor` for a footer note; `title` is not a copy field. Present the actual returned image or moving preview using the host's native image/resource presentation; a prose description does not show the preview. If the host collapses tool images, the existing image remains in that tool result: open it when supported instead of rendering again. State a real host display limitation plainly rather than claiming an unseen preview was shown.

### 3. Saved Studio Creative Workflows
For campaign design or editing existing work, do not generate generic standalone previews:
- **Inspect State:** Use `formatry_get_studio_creative` to read the exact persisted revision.
- **Preview Saved Creative:** Use `formatry_create_studio_creative_preview` for Images stills. For Animation, use `formatry_create_studio_animation_preview` to inspect the moving WebP.
- **Apply Edits:** Use the explicit operation tool (e.g. `formatry_set_studio_copy` for copy, `formatry_apply_studio_preset` for presets) with matching target IDs, UUID `commandId`, exact `expectedRevision`, and stable `idempotencyKey`. Re-read the creative revision and preview the exact updated revision after changes.
- **Campaign Creation & Multi-variant details:** See [references/campaign-export-workflow.md](references/campaign-export-workflow.md).
- **Animation Details:** See [references/animation-banners.md](references/animation-banners.md).

### Bloop Scenes
For an existing Bloop Templates or Camera scene, discover it with `formatry_list_bloop_scenes` and read the exact revision with `formatry_get_bloop_scene`. Preserve the returned scene mode and document; match source metadata by media ID. Discover independently saved designs with `formatry_list_creative_variants` or read a named design with `formatry_get_creative_variant`.

For an authorized scene change, preserve the full read document and its existing media, then call `formatry_save_bloop_scene` with the exact `expectedRevision`, scene `mode` and a stable `idempotencyKey`. Refer to unchanged files as `{id, retained:true}`; use the tool schema for new workspace assets or verified creative sources. To copy a saved media file to a new scene in the same project, call `formatry_stage_bloop_scene_copy` with the source revision, source and target IDs, and a stable key; then pass its `stagedId` and `copyFrom` with the target media ID to `formatry_save_bloop_scene`. The copy uses workspace storage, requires `creatives:read` and `creatives:write`, and rejects a missing or changed source. Retry an interrupted staging operation with the same arguments and key; do not create a replacement while its outcome is unresolved. New asset or creative references require `assets:read` or `artifacts:read` respectively. On conflict, re-read and reconcile rather than overwriting a newer scene.

To prepare a creative source, quote one saved size with `formatry_create_studio_export_quote`, `rasterSource:true`, `scope:"selected"`, `sizeId`, and the desired `variantRef`. Quoting does not start a job. Follow the existing free/paid confirmation and delivery workflow below; never start a paid job without approval of its exact cost. Scene rendering and export require a working interactive Bloop client; these tools save data, not rendered Bloop output. They do not provide a client export runner.

### 4. Quoting and Delivery
1. Call `formatry_create_studio_export_quote` with `current` or `selected` output scope to display the output set, billing mode, and applicable cost/allowance.
2. For free raster quotes: confirm the authorized output set via `formatry_confirm_studio_export_quote` using the quote ID and idempotency key. Honor any request to wait for separate confirmation; a quote-only request never authorizes export.
3. For non-free Images or Animation: inspect balance, present the fresh quote's ordinary credit cost (`fundingSource: account_balance`), and require explicit approval before calling `formatry_confirm_credit_export` with exact matching `approvedUnits`.
4. Await completion with `formatry_wait_for_generation_job`, verify a ready `formatry_get_artifact_manifest`, and retrieve files using `formatry_download_artifact_file` (or the native file helper in Codex).

If a confirmation response is lost or unclear, call `formatry_get_studio_export_quote_status` with the same quote and original confirmation idempotency key. An `issued` result is only a momentary observation: the confirmation may still be in flight. Preserve that quote and key and reconcile the same confirmation before creating another quote; do not infer that no job or charge occurred.

### 5. Local File Handling in Codex
Use the bundled helper `scripts/formatry-files.mjs` for local filesystem files. Local paths are never passed to remote MCP tools. For local uploads use `formatry_prepare_asset_upload` and `formatry_complete_asset_upload`; for downloads use `formatry_prepare_artifact_download`. See [references/native-file-helper.md](references/native-file-helper.md) for complete file and video container guidelines.

## Boundaries

When the user wants to edit visually, call `formatry_open_studio` with the saved creative's `projectId` and `creativeId`. In MCP Apps hosts this opens the interactive surface for that same creative. A successful opener alone does not prove the interface appeared. After manual edits, read the current saved revision before the next agent command; reconcile conflicts instead of overwriting newer changes. If the host lacks embedded UI support, state that limitation and continue with actual tool previews and delivered files.

- Support Images (PNG/JPG/WebP) and Animation (animated WebP, GIF, MP4). The separate Studio Video workspace and HTML5 export are unavailable. Saved Bloop Templates and Camera scene data is handled by the scene tools above; a Bloop client remains responsible for its visual playback and export. Native file ingestion can store an existing video in the `media` slot; it cannot bind that video into an Images or Animation scene. App Store packs, review documents and editable vector outputs remain outside this plugin.
- Do not call internal Formatry admin, payment, worker, renderer, or storage routes.
- Do not print API keys, signed upload URLs, signed download URLs, cookies, or payment data.
- Do not store raw IP addresses, user agents, client markers, temporary trial secrets, or signed URLs in evidence.
- A preview is not a downloadable deliverable. Require a succeeded generation job and ready artifact manifest before returning files. Never initiate checkout or purchase credits/subscriptions. Non-free exports consume only the exact approved cost from the existing ordinary account balance through `formatry_confirm_credit_export`. Animation never uses the free-image confirmation route.
- Pass local paths only to the bundled helper under the host's ordinary filesystem and execution permissions. Never put local paths into remote MCP arguments. The local trial tool and developer-only stdio server are not part of this workflow.
