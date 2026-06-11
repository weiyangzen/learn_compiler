# Research: sources/mold/test/gdb-index-compress-output.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/gdb-index-compress-output.sh`
Purpose: validates `--gdb-index` together with compressed debug sections across shared library and executable outputs. Important symbols/config: builds `b.so` with `--compress-debug-sections=zlib-gabi`, exe with `zlib`; GDB backtrace must recover `hello`, `greet`, `main`. Dependencies/integration: requires native-ish run, `gdb`, and debug info tooling. Risks/study notes: exercises debug index generation, compression formats, and actual debugger consumption.
