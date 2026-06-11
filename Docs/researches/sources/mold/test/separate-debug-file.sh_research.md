# Research: sources/mold/test/separate-debug-file.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/separate-debug-file.sh`
Purpose: broad regression for `--separate-debug-file`, with and without build IDs and with compressed debug sections. Important symbols/config: executable gets `.gnu_debuglink`, companion `.dbg` file must be GDB-usable, free of internal PHDR/EHDR leaks or corrupt symbols, and compressed when requested. Dependencies/integration: strong binary-tooling/debugger interoperability test. Risks/study notes: comments reference prior corruption issue `#1535`.
