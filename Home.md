Welcome to the ICT OpenWebUI Fork

# jp_dev and prod Branch Differences

## Overview

The `jp_dev` and `prod` branches are based on Open WebUI with custom modifications for ICT / Salas O'Brien deployment.

Current rebased `jp_dev` target:

- Open WebUI version: `0.10.2`
- Fork baseline: custom ICT / Salas O'Brien deployment features layered on top of upstream Open WebUI
- Important: some fork features require re-validation after upstream rebases because Open WebUI frequently changes internal APIs, memory handling, tool execution, and frontend settings components.

---

## Custom Modifications

### 1. Tool Server Connection Error Handling

**What Changed:**

- Better error messages when tool server connections fail.
- Detection and warnings for content blockers that may interfere with tool server connectivity.
- Improved user feedback during tool server setup.
- Tool server connection failures are surfaced to the user instead of silently failing.

**Files Modified:**

- `src/lib/components/AddToolServerModal.svelte`
- `src/lib/components/chat/Settings/Integrations.svelte`
- `src/lib/i18n/locales/en-US/translation.json`
- `src/routes/(app)/+layout.svelte`
- `src/lib/apis/index.ts`

---

### 2. Secret Management for Microsoft OAuth

**What Changed:**

- Replaced direct environment variable access with `get_secret()` for Microsoft OAuth credentials.
- Enables Microsoft OAuth credentials to be sourced from Azure Key Vault.
- Keeps environment variable fallback behavior for local/dev deployments.

**Files Modified:**

- `backend/open_webui/config.py`
- `backend/open_webui/secrets.py`

---

### 3. WEBUI_SECRET_KEY Management

**What Changed:**

- Application initialization uses `get_secret()` for `WEBUI_SECRET_KEY` retrieval.
- Keeps compatibility with legacy secret/env names where applicable.
- Centralizes secret loading logic for better security and easier Azure Key Vault integration.

**Files Modified:**

- `backend/open_webui/__init__.py`
- `backend/open_webui/secrets.py`
- `backend/open_webui/env.py`

---

### 4. Content Blocks in Chat Response

**What Changed:**

- Added support for including tool results in chat responses.
- Updated internal key naming from `__active_tool_results__` to `__content_blocks__`.
- Better rendering and preservation of tool execution results in chat responses.
- Tool outputs can be surfaced as structured message content instead of being lost during middleware processing.

**Files Modified:**

- `backend/open_webui/utils/middleware.py`
- `src/lib/components/chat/Messages/ResponseMessage.svelte`
- `src/lib/components/common/ToolCallDisplay.svelte`

---

### 5. File Upload Error Message Improvements

**What Changed:**

- Enhanced error messages when file uploads are blocked due to "Allowed File Extensions" restrictions.
- Error messages explicitly state which file type was rejected and which file types are allowed.
- Fixed exception handling to preserve specific error messages instead of replacing them with a generic "Error uploading file" message.
- Improved frontend propagation of backend upload errors.

**Before:**

> "Error uploading file"

**After:**

> "File type '.pdf' is not allowed. Allowed types: txt, docx, md"

**Files Modified:**

- `backend/open_webui/routers/files.py`
- `src/lib/apis/files/index.ts`
- `src/lib/components/chat/MessageInput.svelte`

---

### 6. Memory Import/Export with Batch API

**What Changed:**

- Added "Export Memories" button to the Manage Memory modal.
- Added "Import Memories" button that accepts a JSON file and bulk-imports memories.
- Added batch memory API support for faster imports.
- Added loading/importing states so users get clear feedback during imports.
- Batch import generates embeddings and upserts memory vectors in chunks to avoid vector DB batch-size limits.

**Original Export Format:**

```json
[
  "User prefers dark mode",
  "User's favorite language is Python",
  "User works in healthcare IT"
]
```

**Important 0.10.2 Update Note:**

Open WebUI's memory system has changed significantly. Memories now include additional fields such as:

- `content`
- `type`
- `path`
- `meta`
- `created_at`
- `updated_at`

The current fork feature should be updated to preserve these fields during export while still accepting the old JSON array-of-strings format for backward compatibility.

**Recommended Future Export Format:**

```json
[
  {
    "content": "User prefers dark mode",
    "type": "user",
    "path": null,
    "meta": {}
  },
  {
    "content": "User works in healthcare IT",
    "type": "context",
    "path": "work/profile",
    "meta": {
      "source": "import"
    }
  }
]
```

**Files Modified:**

- `src/lib/components/chat/Settings/Personalization/ManageModal.svelte` - UI: export/import buttons, loading states
- `src/lib/apis/memories/index.ts` - Frontend API: `addMemoriesBatch()` function
- `backend/open_webui/routers/memories.py` - Backend API: batch memory import endpoint
- `backend/open_webui/models/memories.py` - Model: batch memory insert support

---

### 7. Open Terminal File Persist + Transfer Tools

**What Changed:**

- Added an `ext` folder under `backend/open_webui` for fork-specific extensions.
- Added `terminal_persist_tool.py` to support file transfer between the terminal instance and Open WebUI.
- Allows terminal-generated files to be persisted into Open WebUI's file system.
- Allows stored Open WebUI files to be transferred back to the terminal instance.

`terminal_persist_tool` returns:

- `file_id`
- `download_url`, e.g. `/api/v1/files/{file_id}/content`
- `download_markdown`, e.g. `[Download simple.txt](/api/v1/files/{file_id}/content)`

Reverse transfer supports:

- `file_id`
- `path` - destination path on the terminal machine; trailing slash means directory target

**Files Modified:**

- `backend/open_webui/ext/terminal_persist_tool.py`
- `backend/open_webui/ext/__init__.py`
- `backend/open_webui/utils/tools.py`
- `backend/open_webui/routers/terminals.py`
- `src/lib/apis/terminal/index.ts`
- `src/lib/components/chat/XTerminal.svelte`

---

### 8. Capture Audio Feature

**What Changed:**

- Added a new chat input option under Capture named "Capture Audio".
- Records two audio streams simultaneously in chunks.
- User selects audio sources when starting capture.
- Supports meeting-style transcription workflows.
- Added transcript combination/deduplication logic.
- Modified transcription behavior to support diarization via Azure AI Speech where applicable.
- Added helper utilities for normalizing and combining meeting audio transcripts.

**Files Modified:**

- `backend/open_webui/routers/audio.py`
- `backend/open_webui/ext/audio_transcription.py`
- `src/lib/apis/audio/index.ts`
- `src/lib/components/chat/MessageInput.svelte`
- `src/lib/components/chat/MessageInput/InputMenu.svelte`
- `src/lib/components/chat/MessageInput/MeetingAudioCapture.svelte`
- `src/lib/ext/meeting-audio-transcript.ts`

**Commits:**

- [55ed65b](https://github.com/I-C-Thomasson-Associates/open-webui/commit/55ed65bb76cd96462c06dfc2cc12377e7a095517) - feat: add Capture Audio to chat options
- `780fd942d` - feat: separate audio streams for meeting audio capture, transcribe both and combine resulting transcriptions
- `a10810c18` - refactor capture audio changes / transcription formatting
- `04e784052` - fix: dedup generated transcripts

---

### 9. `DATABASE_URL` Modifications

**What Changed:**

- `DATABASE_URL` can be retrieved from the secrets manager / Azure Key Vault.
- PostgreSQL URLs can be adjusted to include the expected database name and SSL mode.
- Supports hosted database connection strings where the base URL is stored in Key Vault.

**Example Logic:**

```python
if 'postgre' in DATABASE_URL:
    log.info('Using DATABASE_URL from secrets manager or environment variable.')
    DATABASE_URL = DATABASE_URL + '/openwebui?sslmode=require'
```

**Files Modified:**

- `backend/open_webui/env.py`
- `backend/open_webui/secrets.py`

**Commit:**

- [e40ae2a](https://github.com/I-C-Thomasson-Associates/open-webui/commit/e40ae2af7bd51b8a6718ad120b811fc5bcfe9cb6)

---

### 10. OAuth Callback Proxy for Tool Servers

**What Changed:**

- Added UI support to configure `auth_callback_proxy` on tool servers.
- Added backend callback proxy middleware to match configured host/path and forward OAuth callback requests to the target URL.
- Added centralized validation for callback proxy config:
  - host
  - path
  - target URL
- Aligned API validation errors between frontend and backend.
- Updated callback target handling to require HTTPS URLs and keep runtime proxy behavior consistent with validation.
- Prevents unsafe callback proxy configurations.

**Files Modified:**

- `src/lib/components/AddToolServerModal.svelte`
- `backend/open_webui/main.py`
- `backend/open_webui/routers/configs.py`
- `backend/open_webui/utils/asgi_middleware.py`
- `backend/open_webui/utils/auth_callback_proxy_security.py`

**Commits:**

- [1c21e8209](https://github.com/I-C-Thomasson-Associates/open-webui/commit/1c21e820965af920a81a44e2a197314527574f7f) - feat: add AuthCallbackProxyMiddleware and UI support for OAuth callback proxy configuration
- [a39bd0819](https://github.com/I-C-Thomasson-Associates/open-webui/commit/a39bd08190ecc4fee12e541c5f12247d8c3ba008) - feat: implement auth callback proxy validation and security enhancements
- [aac1c4257](https://github.com/I-C-Thomasson-Associates/open-webui/commit/aac1c4257d9834a9b87f78999ad529b832285117) - feat: enforce HTTPS for auth callback proxy configuration and validation

---

### 11. Terminal Tool Gateway

**What Changed:**

- Added a gateway that allows terminal sessions to call configured tool servers through Open WebUI.
- Adds seeded request headers for terminal-originated tool calls.
- Supports endpoint discovery from tool server OpenAPI specs.
- Adds validation and allowlisting for gateway request paths and methods.
- Avoids forwarding browser/session credentials directly to terminal-hosted calls.

**Files Modified:**

- `backend/open_webui/ext/terminal_tool_gateway.py`
- `backend/open_webui/routers/terminals.py`
- `backend/open_webui/utils/tools.py`
- `backend/open_webui/main.py`
- `src/lib/components/AddToolServerModal.svelte`

**Commits:**

- `e521d7ae3` - feat: add terminal tool gateway integration and update proxy handling
- `c50bead57` - feat: implement terminal tool gateway configuration in AddToolServerModal
- `f767071bb` - feat: add methods for gateway request validation and endpoint listing

---

## 12. Salas O'Brien Analytics Endpoint

**What Changed:**

- Added a custom `salasobrien` backend router exposing an admin-only analytics endpoint for Power BI chargeback reporting.
- Added a `salasobrien_cost` utility that resolves the USD cost of each assistant message from token usage.
- Reads per-assistant-message rows directly from the `chat_message` table (token usage, model id/name, chat metadata, user identity).
- Attributes each message to a business unit via the user's group membership.
- Prices OpenRouter messages from the provider-supplied cost and Azure Foundry messages from a Key Vault rate table.

**Endpoint:**

`GET /api/v1/salasobrien/analytics` — admin-only (`get_admin_user`).

Query parameters:

- `start` (required) — epoch seconds, inclusive
- `end` (required) — epoch seconds, exclusive (window must not exceed 366 days)
- `group` (optional) — filter to a single business unit / group name
- `cursor` (optional) — opaque cursor returned as `next_cursor` from the previous page
- `limit` (optional) — rows per page, default 10,000, max 100,000

**Response Format:**

```
{
  "rows": [
    {
      "timestamp": 1745539200,
      "chat_id": "…",
      "chat_title": "Submittal review",
      "user_id": "…",
      "user_email": "user@salasobrien.com",
      "user_name": "First Last",
      "business_unit": "Engineering",
      "model": "FOUNDRY.gpt-5.4",
      "model_name": "GPT-5.4",
      "prompt_tokens": 1200,
      "completion_tokens": 340,
      "total_tokens": 1540,
      "cost_usd": 0.008100
    }
  ],
  "next_cursor": "MTc0NTUzOTIwMDp…"
}
```

`next_cursor` is `null` on the final page. To page through a window, pass the returned `next_cursor` back on the next request until it is `null`.


**Cost Resolution (`salasobrien_cost.py`):**

- **OpenRouter models** — the `cost` field is already present in the usage block and is trusted/passed through directly. No rate table needed.
- **Azure Foundry models** — do not return cost, so cost is computed from token counts × per-million rates loaded on every request from Key Vault secret `FOUNDRY-MODEL-RATES` (only Foundry models need entries).
- Supports tiered pricing (`tier_threshold` + `*_long` rates) and a cached-token discount via `prompt_tokens_details.cached_tokens`.
- **Custom agents** log under their own id (which has no pricing info); the route substitutes the agent's base model so the Foundry rate path can price them.
- Messages with zero prompt and zero completion tokens resolve to `null` cost (guards historical rows with no usage).

**Foundry Rate Table Format:**

The rate table maps the model id — lowercased with the `foundry.` prefix stripped (e.g. `FOUNDRY.gpt-5.4` → `gpt-5.4`) — to its per-million-token rates. Entries may add `tier_threshold` and `*_long` rates for tiered pricing.

```
{
  "gpt-5.5":  { "input": 5.00, "cached_input": 0.50, "output": 30.00 },
  "gpt-5.4":  {
    "input": 2.50, "cached_input": 0.25, "output": 15.00,
    "input_long": 5.00, "cached_input_long": 0.50, "output_long": 22.50,
    "tier_threshold": 272000
  },
  "deepseek-v3.2": { "input": 0.58, "cached_input": 0.58, "output": 1.68 }
}
```

**Files Modified:**

- `backend/open_webui/routers/salasobrien.py` — analytics endpoint, cursor pagination, BU attribution
- `backend/open_webui/utils/salasobrien_cost.py` — cost resolution, Foundry rate loading from Key Vault
- `backend/open_webui/main.py` — router registration under `/api/v1/salasobrien`
- `src/lib/apis/analytics/index.ts` — frontend API bindings

**Commits:**

- `cc77aa133` — adding salasobrien.py router with analytics endpoint and util for cost analysis
- `8951f692b` / `1924f4444` — routing model rates logic to pull from Key Vault
- `2076c7572` / `dceba3bf5` — updating route to include model names
- `6b738f885` / `36ec1fcf5` — fix: update salasobrien route for analytics
- `b933686d5` / `c32196ce8` — fix: re-register salasobrien router dropped in upstream merge

---

### 13. Usage Tab and Usage Limits

**What Changed:**

- Added a user-facing Usage tab in Settings.
- Added backend usage routes and utilities.
- Tracks usage/cost information for users.
- Supports tier/rate configuration from secrets.
- Integrates with Redis-backed usage counters where configured.

**Files Modified:**

- `backend/open_webui/routers/usage.py`
- `backend/open_webui/utils/usage_limits.py`
- `backend/open_webui/main.py`
- `src/lib/apis/usage/index.ts`
- `src/lib/components/chat/Settings/Usage.svelte`
- `src/lib/components/chat/SettingsModal.svelte`

**Commits:**

- `30919d85f` / `5a1974e02` - feat: add usage tab in user settings
- `ab75b8fc0` / `99ef70d78` - fix: UI changes for Usage tab

---

### 14. Tool Result Attachment Handling

**What Changed:**

- Tool results can return file attachments.
- Supports base64 payloads and metadata processing.
- Detects attachment-style tool responses and stores them as Open WebUI files.
- Adds generated file metadata to chat/tool output.
- Improves handling of text content decoding for attachment-like responses.

**Files Modified:**

- `backend/open_webui/ext/tool_result_files.py`
- `backend/open_webui/utils/middleware.py`
- `backend/open_webui/utils/tools.py`
- `src/lib/components/common/ToolCallDisplay.svelte`

**Commits:**

- `7b3933ef9` / `711815e17` - feat: implement tool result attachment handling with base64 support
- `c2b71b204` / `e00675b82` - feat: enhance tool result attachment handling with text content decoding
- `68135c336` / `74078256c` - feat: enhance file handling in tool result attachments with improved metadata processing

---

### 15. Image Edit Normalization

**What Changed:**

- Added helpers to normalize image edit inputs before forwarding them to OpenAI-compatible image edit APIs.
- Converts or normalizes image data to PNG where needed.
- Helps avoid API failures caused by unsupported image formats or malformed image payloads.

**Files Modified:**

- `backend/open_webui/ext/image_edit_normalization.py`
- `backend/open_webui/routers/images.py`
- `backend/open_webui/config.py`

**Commit:**

- `65319ee48` / `f2727c2c6` - feat: add image edit normalization helpers for PNG conversion

---

### 16. Azure OpenAI / Foundry Request Handling

**What Changed:**

- Improved Azure OpenAI / Foundry request handling.
- Added support for Azure-specific model URL behavior.
- Improved handling of Azure API request parameters.
- Added compatibility logic for model/deployment names and API-version-specific payloads.
- Added debug logging during development, then removed noisy debug logs after validation.

**Files Modified:**

- `backend/open_webui/routers/openai.py`

**Commits:**

- `28a844162` / `d96c91cd8` - fix: update Azure API request handling and add debug logging
- `5d00d4ec9` / `338068681` - refactor: remove debug logging from generate_chat_completion function

---

### 17. Workspace/User Permission Extensions

**What Changed:**

- Added user permission controls for workspace resources.
- Extended permissions for models, prompts, tools, skills, channels, import/export, and sharing behavior.
- Added related backend and frontend permission handling.

**Files Modified:**

- `backend/open_webui/models/groups.py`
- `backend/open_webui/routers/configs.py`
- `backend/open_webui/routers/skills.py`
- `src/routes/(app)/+layout.svelte`
- `src/lib/i18n/locales/en-US/translation.json`
- `src/lib/constants/permissions.ts`

**Commits:**

- `2dbf46537` / `97ab31078` - feat: add user permissions for workspace models, prompts, and tools
- `2a1bab754` / `9f36c91f8` - feat: add USER_PERMISSIONS_FEATURES_CHANNELS configuration and update requirements

---

### 18. Skills and PostgreSQL Compatibility Fixes

**What Changed:**

- Added validation to prevent duplicate skill names.
- Fixed skill retrieval behavior for PostgreSQL-backed deployments.
- Fixed handling of `function_name_filter_list` for both PostgreSQL and SQLite.
- Added support for both list and string representations where upstream behavior varied.

**Files Modified:**

- `backend/open_webui/routers/skills.py`
- `backend/open_webui/models/skills.py`
- `backend/open_webui/utils/tools.py`

**Commits:**

- `47e127ac0` / `42b9251a6` - feat: add validation to prevent duplicate skill names and fix PostgreSQL database for skill retrieval
- `7b180daa3` / `8c1c1dabd` - fix: handle function_name_filter_list for both PostgreSQL and SQLite
- `3857c105f` / `5318e38f3` - fix: handle function_name_filter_list for both list and string formats

---

### 19. Share Permissions and Database Dialect Fixes

**What Changed:**

- Improved JSON extraction for share permissions based on database dialect.
- Added compatibility fixes for SQLite and PostgreSQL JSON behavior.
- Fixed share permission handling in areas that use serialized JSON permissions.

**Files Modified:**

- `backend/open_webui/models/chats.py`
- `backend/open_webui/models/chat_messages.py`
- `backend/open_webui/routers/skills.py`
- `backend/open_webui/models/access_grants.py`

**Commit:**

- `89cddca41` / `d8ba6088a` - fix: enhance JSON extraction for share permissions based on database dialect

---

### 20. Package and Dependency Updates

**What Changed:**

- Added and pinned packages required by fork features.
- Added Azure Key Vault dependencies.
- Added memory and model routing dependencies.
- Updated package lock files after dependency changes.
- Adjusted PyMongo compatibility across upstream changes.

**Files Modified:**

- `backend/requirements.txt`
- `package-lock.json`
- `package.json`

**Notable Dependencies:**

- `azure-identity`
- `azure-keyvault-secrets`
- `azure-storage-blob`
- `litellm`
- `mem0ai`
- `pymongo`

**Commits:**

- `6f5024f33` / `ddc9fb441` - feat: add mem0ai package for memory management
- `eaed3ffc2` / `021280a0d` - feat: add litellm to requirements
- `2683f3f0a` / `10f00938c` - fix: pin pymongo version
- `36bad7328` / `9a7ea5439` - regenerate package-lock

---

### 21. Docker Build Workflow Changes

**What Changed:**

- Updated Docker image build workflow for fork deployment needs.
- Added workflow-dispatch controls for different image variants.
- Refactored workflow eligibility checks.
- Fixed conditional syntax for job execution.
- Renamed/adjusted Docker build workflow after upstream merge conflicts.

**Files Modified:**

- `.github/workflows/docker.yaml`
- `.github/workflows/docker-build.yaml`

**Commits:**

- `5c559a5bb` / `1b8982586` - update workflow file
- `e50a8e9be` / `c225d4510` - fix: rename docker-build for merge
- `38d43dc0f` / `3c53de8f1` - refactor: streamline Docker workflow eligibility checks
- `5cd246936` / `7d06989f3` - fix: update conditional syntax for job execution in Docker workflow

---

## Deployment Notes

**Prerequisites:**

- `get_secret()` must be configured in the deployment environment.
- Azure Key Vault access must be available when using Key Vault-backed secrets.
- Microsoft OAuth credentials should be stored in Azure Key Vault or equivalent secret storage.
- Database connection strings may be sourced from Azure Key Vault.
- Redis should be configured if usage-limit tracking is enabled.
- Terminal gateway and terminal file transfer features require terminal server compatibility.
- Azure AI Speech configuration is required for diarization/capture-audio workflows that depend on Azure transcription.

**Important:**

These changes are intended to be reflected in both the `jp_dev` and `prod` branches.

After rebasing onto a newer upstream Open WebUI version, verify the following before deployment:

- Memory import/export still matches the current Open WebUI memory schema.
- Capture Audio route and frontend API signatures still match.
- Terminal gateway routes are registered.
- OAuth callback proxy middleware is registered.
- Salas O'Brien analytics and Usage routers are registered exactly once.
- Tool result attachment handling is still wired into middleware/tool execution.
- `get_secret()` is still used for sensitive values that should come from Key Vault.