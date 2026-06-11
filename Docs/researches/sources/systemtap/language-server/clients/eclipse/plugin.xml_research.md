# Research: sources/systemtap/language-server/clients/eclipse/plugin.xml

Source group: `group-007651-8e8ce225964e`
Grouped report: `Docs/researches/groups/group-007651-8e8ce225964e_research.md`

## `sources/systemtap/language-server/clients/eclipse/plugin.xml`
**Purpose:** Eclipse plugin manifest wiring `.stp` files to a generic editor plus an LSP4E server. **Important symbols/config:** Defines content type `com.redhat.systemtaplanguageserver`, binds it to `org.eclipse.ui.genericeditor.GenericEditor`, and maps it to server id `com.redhat.systemtaplanguageserver.server`. **Dependencies/integration:** Depends on Eclipse extension points `org.eclipse.ui.editors`, `org.eclipse.lsp4e.languageServer`, and `org.eclipse.core.contenttype.contentTypes`, plus the Java provider class below. **Risks/study notes:** This file is declarative and thin; actual launch behavior lives in `StapStreamConnectionProvider`.
