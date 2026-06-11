# Research: sources/systemtap/language-server/clients/vscode/package.json

Source group: `group-007651-8e8ce225964e`
Grouped report: `Docs/researches/groups/group-007651-8e8ce225964e_research.md`

## `sources/systemtap/language-server/clients/vscode/package.json`
**Purpose:** VS Code extension manifest for the SystemTap language server client. **Important symbols/config:** Declares language id `systemtap`, `.stp` extension association, activation on `onLanguage:systemtap`, main entry `out/client`, compile/watch scripts, and VS Code engine `^1.62.0`. **Dependencies/integration:** Uses `vscode-languageclient` at runtime and TypeScript tooling for build output. **Risks/study notes:** The runtime dependency on `"package.json": "^2.0.1"` looks unusual and may be vestigial; the manifest only declares language registration, not richer editor features.
