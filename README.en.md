# dsh-input-assist

The 0.13.10 target is Windows x64, Node 24.22.3, source-Web DSH 0.4.0-alpha.2 and the Host's Cordis 4.2.2-alpha.4. Published build dependencies form one consistent SDK generation; source-Web runtime resolution must use the Host's SDK instead of a nested plugin copy. Completion behavior and user configuration are unchanged. See [tested-environment.json](tested-environment.json) for the verification scope; this fork does not maintain an older-Host or cross-platform test matrix. The current Host already provides the native completion and ignorable event interfaces: do not apply the historical Host patch to it.

Maintenance version 0.13.2 integrates the upstream 0.8.0 legacy FIM settings and mid-sentence Tab acceptance fixes. The default entry remains native completion; reference context, shared preferences and request history remain unchanged.

本分支的使用、安装与兼容说明统一维护在 [README.md](README.md)。

Completion settings are shared across the page. After the first successful read, switching conversations or reopening the menu uses cached settings immediately. Settings changes refresh in the background without locking the model picker. Host resets discard old settings; failed reads show an error and retry on the next opening.

The clock icon next to completion settings opens the latest 100 completion requests across conversations. Each row shows status, provider/model, duration, returned token usage and result preview. Open a row to inspect the exact prompt and sent context, result/error and first-token latency. Requests are recorded from this version onward; existing logs are not imported. Success, empty, cancellation, timeout and failure are retained in the local DSH JSON KV unit `storages/input_completion_history.json`, capped at 100 starts. Restarted pending rows become interrupted. Missing usage is shown as not returned, including streams stopped early at a line break or character limit. Tab acceptance is not tracked. Official storage and storage-json plugins are required and included in the base bundle.

Settings are grouped into reference content, continuation instructions, and speed/length. Numeric and prompt edits save when editing finishes; incomplete or out-of-range edits are not submitted. History can be searched by conversation title, model or suggestion, and filtered by completion status. Source names come from the live Session Controller; clicking closes the dialog and uses official workspace navigation, preserving direct-parent addresses for child conversations. Missing sources cannot be opened; metadata failures can be retried. IDs and output limits are collapsed under Request details.

Disabling a reference ignores hidden incomplete numeric edits. Explicitly captured clipboard text survives conversation navigation in the same page and is released on refresh, plugin unload or manual clear.

Expired browser authentication asks users to reopen the page from DSH. Refused requests and invalid service responses display recovery hints instead of JSON parsing errors.

### 0.13 autosave

The popover has no Save button. Switches and model choices apply immediately and save automatically. Advanced numeric edits save on blur, Enter or dialog close; prompts save on blur or Enter. Shift+Enter inserts a line break. Incomplete or out-of-range edits remain unsent. Page-scoped writes continue across conversation navigation. Failed writes restore confirmed settings with a visible error and retry.

Pinned history search and filters cover all, complete, cancelled, errors and no suggestion. Errors include failures, timeouts and interrupted requests. Cancelled rows use short previews while request details retain original records.

## Display language

Plugin list names and descriptions follow the DSH Chinese or English language setting.

> Version 0.13.11 targets DSH 0.4.0-rc.1 (upstream a27af8b2726eccfcbdbffc1c79b5100248bb81bc); validation and deployment are pending.
