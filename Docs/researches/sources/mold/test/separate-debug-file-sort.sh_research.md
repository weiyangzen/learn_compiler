# Research: sources/mold/test/separate-debug-file-sort.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/separate-debug-file-sort.sh`
Purpose: checks `--separate-debug-file` output keeps debug string ordering sane across mixed DWARF32/DWARF64 inputs. Important symbols/config: `exe.dbg` is locked via `flock`, `.debug_line_str` is inspected so `a.c` precedes `b.c` if both appear. Dependencies/integration: separate-debug packaging plus debug-section sorting. Risks/study notes: relies on `MOLD_DEBUG=1` for stable map/debug behavior.
