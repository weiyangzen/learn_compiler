# Research: sources/mold/test/dead-debug-sections.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/dead-debug-sections.sh`
Purpose: checks that linking with debug info and dead duplicate C++ static constructors still yields a runnable binary and valid DWARF. Important symbols/config: two translation units each define `Foo` and globals `x`/`y`, third unit prints `msg`; guarded by `dwarfdump` availability. Dependencies/integration: uses `$CXX -g`, runtime check, then `dwarfdump $t/exe`; exercises debug-section preservation under normal link. Risks/study notes: the test is intentionally weak on exact contents and only asserts DWARF readability, so it catches corruption more than semantic debug regressions.
