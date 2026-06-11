# Research: sources/systemtap/language-server/clients/vscode/tsconfig.json

Source group: `group-007651-8e8ce225964e`
Grouped report: `Docs/researches/groups/group-007651-8e8ce225964e_research.md`

## `sources/systemtap/language-server/clients/vscode/tsconfig.json`
**Purpose:** TypeScript build configuration for the VS Code client. **Important symbols/config:** CommonJS modules, ES2019 target/lib, `src` as root, `out` as output, source maps enabled. **Dependencies/integration:** Matches the `package.json` build scripts that call `tsc -b`. **Risks/study notes:** Very small config; any packaging or lint policy lives elsewhere.
