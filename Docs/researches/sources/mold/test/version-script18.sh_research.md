# Research: sources/mold/test/version-script18.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/version-script18.sh`
Purpose: regression for version-script precedence with C++ demangled patterns involving template arguments from another namespace. Important symbols/config: script globally matches `*libalpha::*` but localizes `*libbeta*`; instantiated `libalpha::foo<libbeta::Bar>` should still export. Dependencies/integration: precedence between overlapping demangled patterns. Risks/study notes: subtle but realistic template-name case.
