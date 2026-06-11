# Research: sources/mold/test/dynamic-list2.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/dynamic-list2.sh`
Purpose: extends dynamic-list coverage to mixed C/C++ names and `extern "C++"` matching. Important symbols/config: list file exports C `foo` and C++ `"baz(int)"`; `bar` stays local. Dependencies/integration: ensures linker can parse version-script-like C++ patterns for export lists. Risks/study notes: name matching depends on demangled signatures.
