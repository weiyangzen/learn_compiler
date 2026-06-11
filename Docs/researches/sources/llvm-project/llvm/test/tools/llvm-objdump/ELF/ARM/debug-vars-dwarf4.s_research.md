# Research: sources/llvm-project/llvm/test/tools/llvm-objdump/ELF/ARM/debug-vars-dwarf4.s

Source group: `group-007186-007f186b4a90`
Grouped report: `Docs/researches/groups/group-007186-007f186b4a90_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-objdump/ELF/ARM/debug-vars-dwarf4.s`
Purpose: regression test for `llvm-objdump --debug-vars` on ARM ELF with DWARF4, two functions in one `.text`, and multiple output modes (`--debug-indent`, `--no-show-raw-insn`, `--line-numbers`, `--source`, unicode/ascii). Key symbols/data are `foo`, `bar`, `.debug_loc*`, `.debug_abbrev`, `.debug_info`, `.loc` line records, and FileCheck prefixes that pin exact live-range rendering. Integration is assembler object generation via `llvm-mc` plus disassembly/debug overlay in `llvm-objdump`; risk is extreme brittleness to spacing, tab stops, column widths, or DWARF emission changes. Study note: this is the fullest ARM baseline for how `--debug-vars` aligns variable lifetimes against disassembly/source text.
