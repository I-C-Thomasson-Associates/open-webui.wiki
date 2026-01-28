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

## Deployment Notes

**Prerequisites:**
- `get_secret()` function must be configured in your environment
- Microsoft OAuth credentials stored in Azure Key Vault or equivalent
- Secret management infrastructure must be available

**Important:**
These changes are reflected in both the `jp_dev` and `jp_prod` branches.