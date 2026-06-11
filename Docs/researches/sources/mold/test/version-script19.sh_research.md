# Research: sources/mold/test/version-script19.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/version-script19.sh`
Purpose: checks `local: extern "C++" { foo*; };` hides matching C++ symbols only. Important symbols/config: `foobar()` should be absent from dynsym while `baz()` remains global. Dependencies/integration: C++ local pattern matching. Risks/study notes: mirror image of export-oriented C++ tests.
