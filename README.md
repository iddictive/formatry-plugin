<p align="center">
  <img src="assets/formatry-plugin-icon.png" alt="Formatry" width="96">
</p>

<h1 align="center">Formatry</h1>

<p align="center">Create advertising images from product photos and brand copy, directly inside Codex and Cursor.</p>

<p align="center">
  <a href="#connect">Connect</a> ·
  <a href="#workflow">Workflow</a> ·
  <a href="#local-files-without-studio">Local files</a> ·
  <a href="#status-codes">Status codes</a> ·
  <a href="https://formatry.cc/developers/codex">Docs</a>
</p>

<p align="center">
  <a href="plugins/formatry-api/.codex-plugin/plugin.json"><img src="https://img.shields.io/badge/Codex-plugin-2663EB?style=flat-square" alt="Codex plugin"></a>
  <a href=".cursor-plugin/plugin.json"><img src="https://img.shields.io/badge/Cursor-plugin-111111?style=flat-square" alt="Cursor plugin"></a>
  <a href="https://formatry.cc/api/mcp"><img src="https://img.shields.io/badge/MCP-Streamable%20HTTP-0F766E?style=flat-square" alt="Hosted Streamable HTTP MCP"></a>
</p>

<p align="center">
  <img src="assets/formatry-plugin-preview.png" alt="Formatry plugin preview" width="480">
</p>

The distributed plugin connects directly to the hosted Formatry MCP server (`https://formatry.cc/api/mcp`). Codex discovers Formatry's OAuth metadata from that endpoint, and Cursor uses Formatry's predefined public marketplace client with the exact scopes required by the 28 published tools. Neither install needs a local server, package download, API key, or client secret.

## Connect

### Codex

Install the public Codex plugin without downloading a bundle:

```bash
codex plugin marketplace add iddictive/formatry-plugin
codex plugin add formatry-api@formatry
```

Complete the OAuth browser flow opened by the client. If Codex does not open it automatically, run:

```bash
codex mcp login formatry-api
```

In Codex, start with:

> Check my Formatry connection and tell me the next safe step.

### Cursor

Install the same hosted server through Cursor's native link:

[Install Formatry MCP in Cursor](cursor://anysphere.cursor-deeplink/mcp/install?name=formatry-api&config=eyJmb3JtYXRyeS1hcGkiOnsidXJsIjoiaHR0cHM6Ly9mb3JtYXRyeS5jYy9hcGkvbWNwIiwiYXV0aCI6eyJDTElFTlRfSUQiOiJodHRwczovL2Zvcm1hdHJ5LmNjL29hdXRoL2NsaWVudHMvY3Vyc29yLW1hcmtldHBsYWNlIiwic2NvcGVzIjpbImJhbGFuY2U6cmVhZCIsImFzc2V0czpyZWFkIiwiYXNzZXRzOndyaXRlIiwiam9iczp3cml0ZSIsImpvYnM6cmVhZCIsImFydGlmYWN0czpyZWFkIiwicHJldmlld3M6cmVhZCIsInByZXZpZXdzOndyaXRlIiwicHJvamVjdHM6cmVhZCIsInByb2plY3RzOndyaXRlIiwiY3JlYXRpdmVzOnJlYWQiLCJjcmVhdGl2ZXM6d3JpdGUiLCJwcmVzZXRzOnJlYWQiLCJicmFuZDpyZWFkIl19fX0=)

Cursor's bundled config uses the public client id `https://formatry.cc/oauth/clients/cursor-marketplace` with no client secret. Formatry resolves this identifier server-side and accepts only Cursor's registered browser and local callbacks.

<details>
<summary><strong>Hosted MCP configuration and optional API-key connection</strong></summary>

Codex connects to hosted Streamable HTTP with OAuth as the default credential source:

```json
{
  "mcpServers": {
    "formatry-api": {
      "type": "http",
      "url": "https://formatry.cc/api/mcp"
    }
  }
}
```

Formatry also accepts scoped API-key bearer tokens for direct integrations and existing automation. This is a manual compatibility path, not a marketplace-install requirement:

```bash
export FORMATRY_CC_API_KEY='your-scoped-formatry-key'
codex mcp add formatry-api-key --url https://formatry.cc/api/mcp --bearer-token-env-var FORMATRY_CC_API_KEY
```

Create or rotate a scoped key in [Formatry developer settings](https://formatry.cc/studio/settings/developer) and keep it out of chat and source files.

</details>

## Workflow

1. **Check connection and allowances.** Run `formatry_connection_status`, then `formatry_check_balance` and `formatry_get_preview_quota`. Balance covers generation access; preview quota covers protected previews, and neither guarantees the other.
2. **Prepare assets.** Reuse ready assets with `formatry_list_assets`, or inspect a user-authorized local source using the bundled Node helper (`formatry_prepare_asset_upload` → transfer bytes → `formatry_complete_asset_upload`). Remote MCP receives metadata, not local paths. In ChatGPT or another compatible OpenAI host, `formatry_upload_asset_file` can accept a host-authorized file object with `download_url` and `file_id`.
3. **Create or edit a creative.**
   - **New work:** Call `formatry_start_creative` with a campaign `projectName`, optional `creativeName`, and a stable `idempotencyKey` (requires `projects:write` and `creatives:write`). Retain the returned IDs and revision; use `formatry_add_creative` for additional named blank raster concepts in the same campaign.
   - **Saved Studio creative:** Read its exact revision, then apply user-authorized typed edits with `formatry_apply_studio_command` after explicit confirmation.
   - **Inspect changes:** Call `formatry_create_studio_creative_preview` to inspect that exact revision (use `formatry_create_preview` only for standalone previews without a saved creative, with a stable `idempotencyKey`).
4. **Quote and export.** Read the saved creative revision and call `formatry_create_studio_export_quote` with `current` or `selected` output scope, showing the output set, `billingMode`, `freeUnits`, and `freeRemaining`.
   - After explicit confirmation of a free quote, call `formatry_confirm_studio_export_quote` with the server-issued quote ID and a stable idempotency key.
   - Non-free quotes can use `formatry_confirm_included_export` only with an exact `approvedUnits` value and an existing included subscription/unlimited allowance (never debiting purchased-credit balances).
   - Follow `job.id` through `formatry_wait_for_generation_job`, require a ready `formatry_get_artifact_manifest`, and save files with the local download helper (or `formatry_download_artifact_file` in resource-aware hosts).

Example Codex prompt:

```text
Check my Formatry connection, balance, and preview quota. List my ready Studio assets and create one protected preview, then inspect the saved Studio creative at its exact revision. Propose one typed edit, wait for my confirmation, create its exact preview, then quote downloadable raster files. Show my remaining free allowance and ask before consuming it. Confirm only a free quote and return ready files. Do not start checkout or promote an upgrade.
```

## Status codes

| Code | Meaning |
| --- | --- |
| `401` | Complete or repeat client OAuth sign-in, or replace the key for a manual key connection. |
| `402` | Explain the unavailable allowance or reduce the requested output set without directing a purchase. |
| `403` | The identity needs the returned scope. |
| `409` | Reuse the original request or wait as directed. |
| `422` | Unsupported input. |
| `429` | Rate-limited; check the returned retry/reset time. |

## Local files without Studio

The bundled skill includes [`skills/formatry-api/scripts/formatry-files.mjs`](skills/formatry-api/scripts/formatry-files.mjs) for Node 22+ and standard host shell/filesystem permissions. It is not a local MCP process and does not read Codex credentials.

- **Uploads:** The agent inspects an authorized source, prepares an upload through MCP, passes its encrypted two-minute capability to the helper on stdin, and completes the upload intent.
- **Downloads:** Ready exports use `formatry_prepare_artifact_download` and the same helper to save checksum-verified files in the selected workspace.
- **Safety boundaries:** Capability tickets must never be printed, persisted, or passed in command-line arguments. The helper refuses redirects, workspace escapes, changed sources, and overwriting existing files. Transfer size is capped at 25 MiB per file.

Hosts without permitted shell/filesystem input can use compatible embedded MCP resource paths; remote MCP alone cannot write local disks.

---

Purchased-credit balances, credit sales, checkout, and new subscriptions are outside this plugin.
