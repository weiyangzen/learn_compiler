# Research: sources/mold/test/gdb-index-split-dwarf.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/gdb-index-split-dwarf.sh`
Purpose: checks `.gdb_index` generation when some inputs use split DWARF. Important symbols/config: mixed `-gsplit-dwarf` and regular objects, shared object and executable both linked with `--gdb-index`, runtime must still succeed. Dependencies/integration: validates indexing with external `.dwo`-style metadata arrangement. Risks/study notes: lighter than other GDB tests because it skips actual debugger backtrace.
