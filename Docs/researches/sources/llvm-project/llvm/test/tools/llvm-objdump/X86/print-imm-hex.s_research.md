# Research: sources/llvm-project/llvm/test/tools/llvm-objdump/X86/print-imm-hex.s

Source group: `group-007186-007f186b4a90`
Grouped report: `Docs/researches/groups/group-007186-007f186b4a90_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-objdump/X86/print-imm-hex.s`
Purpose: checks precedence and effect of `--print-imm-hex` vs `--no-print-imm-hex` on x86 disassembly. The instruction mix mirrors the alignment test so both immediates and comments vary. Integration role is CLI formatting control for immediates; risk is mostly output-string changes.
