# Research: sources/llvm-project/llvm/test/tools/llvm-objdump/ELF/ARM/disassemble-all-mapping-symbols.s

Source group: `group-007186-007f186b4a90`
Grouped report: `Docs/researches/groups/group-007186-007f186b4a90_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-objdump/ELF/ARM/disassemble-all-mapping-symbols.s`
Purpose: regression test that `--disassemble-all` does not disable ARM mapping-symbol mode switches between Arm and Thumb code. Key symbols are `armfunc`, `thmfunc`, `.arm`/`.thumb` directives, and padding `.space 2` that must stay data. Integration role is validating mapping-symbol-driven decoder selection in code sections; risk is mixed-mode decoding regressions and misrendering data as `.word` instead of `.short`.
