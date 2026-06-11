# Research: sources/mold/test/relax-got-load.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/relax-got-load.sh`
Purpose: tests GOT-load relaxation and `--no-relax` differences. Important symbols/config: PIC `hello()` loads `msg`; both relaxed and non-relaxed executables run, and on selected architectures disassemblies must differ. Dependencies/integration: relocation relaxation pipeline. Risks/study notes: comment notes x86 still relaxes GOTPCRELX even with `--no-relax`.
