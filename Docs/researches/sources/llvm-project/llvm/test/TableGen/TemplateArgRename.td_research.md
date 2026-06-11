# Research: sources/llvm-project/llvm/test/TableGen/TemplateArgRename.td

Source group: `group-006992-0782db8adfa4`
Grouped report: `Docs/researches/groups/group-006992-0782db8adfa4_research.md`

## `sources/llvm-project/llvm/test/TableGen/TemplateArgRename.td`
Name-collision regression test for template args versus inherited fields. `Before`/`After` and `C1`/`C2` ensure parameter renaming avoids collisions when the same identifier appears in different template/field contexts. It mainly covers symbol-table hygiene.
