Welcome to the ICT OpenWebUI Fork

# jp_dev and jp_prod Branch Differences

## Overview
The `jp_dev` and `jp_prod` branches are based on Open WebUI v0.7.2 (released Jan 10, 2026) with custom modifications for our deployment.

---

## Custom Modifications

### 1. Tool Server Connection Error Handling
**What Changed:**
- Better error messages when tool server connections fail
- Detection and warnings for content blockers that may interfere with tool server connectivity
- Improved user feedback during tool server setup

**Files Modified:**
- `src/lib/components/AddToolServerModal.svelte`
- `src/lib/components/chat/Settings/Tools.svelte`
- `src/lib/i18n/locales/en-US/translation.json`
- `src/routes/(app)/+layout.svelte`

---

### 2. Secret Management for Microsoft OAuth
**What Changed:**
- Replaced direct environment variable access with `get_secret()` function for Microsoft OAuth credentials
- Enables integration with Azure Key Vault for secure credential storage

**Files Modified:**
- `backend/open_webui/config.py`

---

### 3. WEBUI_SECRET_KEY Management
**What Changed:**
- Application initialization now uses `get_secret()` for WEBUI_SECRET_KEY retrieval
- Centralized secret loading logic for better security

**Files Modified:**
- `backend/open_webui/__init__.py`

---

### 4. Content Blocks in Chat Response
**What Changed:**
- Added support for including tool results in chat responses
- Updated internal key naming from `__active_tool_results__` to `__content_blocks__`
- Better rendering of tool execution results in the chat interface

**Files Modified:**
- `backend/open_webui/utils/middleware.py`

---

### 5. File Upload Error Message Improvements
**What Changed:**
- Enhanced error messages when file uploads are blocked due to "Allowed File Extensions" restrictions
- Error messages now explicitly state which file type was rejected AND which file types are allowed
- Fixed exception handling to preserve specific error messages instead of replacing them with a generic "Error uploading file" message

**Before:**
> "Error uploading file"

**After:**
> "File type '.pdf' is not allowed. Allowed types: txt, docx, md"

**Files Modified:**
- `backend/open_webui/routers/files.py`

---

### 6. Memory Import/Export with Batch API
**What Changed:**
- Added "Export Memories" button to the Manage Memory modal that downloads all memories as a clean, editable JSON array of strings (no IDs or metadata)
- Added "Import Memories" button that accepts a JSON file in the same format and bulk-imports memories via a new batch API endpoint
- New `POST /memories/batch/add` backend endpoint that performs bulk DB insert in a single transaction, generates embeddings in batch (leveraging the embedding function's built-in batching), and chunks vector DB upserts to stay within ChromaDB's max batch size limit
- Import button shows "Importing..." loading state with all other buttons disabled during the operation
- Modal now shows "Loading..." text while memories are being fetched instead of the empty state message

**Export Format:**
```json
[
  "User prefers dark mode",
  "User's favorite language is Python",
  "User works in healthcare IT"
]
```

**Files Modified:**
- `src/lib/components/chat/Settings/Personalization/ManageModal.svelte` — UI: export/import buttons, loading states
- `src/lib/apis/memories/index.ts` — Frontend API: `addMemoriesBatch()` function
- `backend/open_webui/routers/memories.py` — Backend API: `POST /memories/batch/add` endpoint
- `backend/open_webui/models/memories.py` — Model: `insert_memories_batch()` method

---

### 7. Open Terminal File Persist + Transfer Tools
**What Changed:**
- Added an `ext` folder under `backend/open_webui` for fork-specific extensions.
- Added `terminal_persist_tool.py` to support file transfer between the terminal instance and Open WebUI.
- `terminal_persist_tool` returns:
  - `file_id`
  - `download_url` (e.g. `/api/v1/files/{file_id}/content`)
  - `download_markdown` (e.g. `[Download simple.txt](/api/v1/files/{file_id}/content)`)
- Added reverse transfer support with `transfer_file_to_terminal` so a stored chat file can be sent back to the terminal machine using:
  - `file_id`
  - `path` (destination path; trailing slash means directory target)

**Files Modified:**
- `backend/open_webui/ext/terminal_persist_tool.py`
- `backend/open_webui/utils/tools.py`
- `backend/open_webui/ext/__init__.py` (extension namespace)

---

### 8. Capture Audio Feature
**What Changed:**
- Added a new option in the chat under `Catpure` named `Capture Audio`. The feature records two audio streams simultaneously in 5min chunks. The sources are chosen by the user when they select the start option.
- Modified the default transcribe audio method to support diarization via Azure AI Speech and helper methods for parsing the result from Azure.

**Files Modified:**
- `backend/open_webui/routers/audio.py`
- `src/lib/apis/audio/index.ts`
- `src/lib/components/chat/MessageInput.svelte`
- `src/lib/components/chat/MessageInput/InputMenu.svelte`
- ADDED - `src/lib/components/chat/MessageInput/MeetingAudioCapture.svelte`

Commit - [55ed65b](https://github.com/I-C-Thomasson-Associates/open-webui/commit/55ed65bb76cd96462c06dfc2cc12377e7a095517#diff-a9e6bb92054e839b5c4090aca07a28e7909919eaa2ecabf4ef1052a1d9a9c133)

---

### 9. `DATABASE_URL` modifications

**What Changed:**
- Added the following code that adds the DB_NAME after pulling the database url from keyvault
```csharp
if 'postgre' in DATABASE_URL:
    log.info('Using DATABASE_URL from secrets manager or environment variable.')
    DATABASE_URL = DATABASE_URL + '/openwebui?sslmode=require'
```
**Files Modified:**
- `/backend/open_webui/env.py`

Commit - [e40ae2a](https://github.com/I-C-Thomasson-Associates/open-webui/commit/e40ae2af7bd51b8a6718ad120b811fc5bcfe9cb6)

---

### 10. OAuth Callback Proxy for Tool Servers
**What Changed:**
- Added UI support to configure auth_callback_proxy on tool servers.
- Added backend callback proxy middleware to match configured host/path and forward OAuth callback requests to the target URL.
- Added centralized validation for callback proxy config (host, path, url) and aligned API validation errors.
- Updated callback target handling to require HTTPS URLs and keep runtime proxy behavior consistent with validation.

**Files Modified:**
- src/lib/components/AddToolServerModal.svelte
- backend/open_webui/main.py
- backend/open_webui/routers/configs.py
- backend/open_webui/utils/asgi_middleware.py
- backend/open_webui/utils/auth_callback_proxy_security.py

**Commits:**
- [1c21e8209](https://github.com/I-C-Thomasson-Associates/open-webui/commit/1c21e820965af920a81a44e2a197314527574f7f) — feat: add AuthCallbackProxyMiddleware and UI support for OAuth callback proxy configuration
- [a39bd0819](https://github.com/I-C-Thomasson-Associates/open-webui/commit/a39bd08190ecc4fee12e541c5f12247d8c3ba008) — feat: implement auth callback proxy validation and security enhancements
- [aac1c4257](https://github.com/I-C-Thomasson-Associates/open-webui/commit/aac1c4257d9834a9b87f78999ad529b832285117) — feat: enforce HTTPS for auth callback proxy configuration and validation

---

## Deployment Notes

**Prerequisites:**
- `get_secret()` function must be configured in your environment
- Microsoft OAuth credentials stored in Azure Key Vault or equivalent
- Secret management infrastructure must be available

**Important:**
These changes are reflected in both the `jp_dev` and `jp_prod` branches.