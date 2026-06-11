# Research: sources/mold/test/sort-debug-info.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/sort-debug-info.sh`
Purpose: baseline debug-info sorting test for DWARF32 before DWARF64 plus ordered `.debug_line_str` content and optional GDB usability. Important symbols/config: `a.c` and `b.c` compiled with different DWARF sizes; map files and line-string dumps are inspected in both link orders. Dependencies/integration: debug-section ordering affects debugger/tool stability. Risks/study notes: optional GDB check only runs natively.
