# Research: sources/systemtap/language-server/clients/vscode/src/client.ts

Source group: `group-007651-8e8ce225964e`
Grouped report: `Docs/researches/groups/group-007651-8e8ce225964e_research.md`

## `sources/systemtap/language-server/clients/vscode/src/client.ts`
**Purpose:** VS Code activation code that starts `stap --language-server` as an LSP client process. **Important symbols:** `activate` creates `LanguageClientOptions` with a SystemTap document selector and a `.clientrc` watcher, then constructs and starts `LanguageClient`; `deactivate` stops it. **Dependencies/integration:** Uses `vscode-languageclient/node` and expects `stap` on `PATH`. **Risks/study notes:** The `.clientrc` watcher is inherited-looking example code and does not appear SystemTap-specific; there is no binary discovery, config surface, or startup error handling here.
