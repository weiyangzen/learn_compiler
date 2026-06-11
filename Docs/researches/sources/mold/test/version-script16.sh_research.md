# Research: sources/mold/test/version-script16.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/version-script16.sh`
Purpose: checks `extern "C++"` patterns in version scripts can match C++ symbols. Important symbols/config: script exports any C++ symbol matching `*foo*`; object defines `foobar()`, which should appear in dynsym. Dependencies/integration: demangled C++ pattern matching in version scripts. Risks/study notes: even though object is compiled with `$CC`, symbol naming still matters.
