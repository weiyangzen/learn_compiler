# Research: sources/systemtap/language-server/clients/eclipse/src/com/redhat/systemtaplanguageserver/StapStreamConnectionProvider.java

Source group: `group-007651-8e8ce225964e`
Grouped report: `Docs/researches/groups/group-007651-8e8ce225964e_research.md`

## `sources/systemtap/language-server/clients/eclipse/src/com/redhat/systemtaplanguageserver/StapStreamConnectionProvider.java`
**Purpose:** Eclipse-side process launcher for the SystemTap language server. **Important symbols:** Constructor builds command list `["stap", "--language-server"]` and sets the working directory to `user.dir`. **Dependencies/integration:** Extends `ProcessStreamConnectionProvider` and implements `StreamConnectionProvider`, so LSP4E uses it to spawn the server process over stdio. **Risks/study notes:** No discovery/fallback logic for the `stap` binary; launch assumptions are intentionally minimal.
