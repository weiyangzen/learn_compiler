# Research: sources/llvm-project/llvm/test/tools/llvm-objdump/MachO/AArch64/aliases.s

Source group: `group-007186-007f186b4a90`
Grouped report: `Docs/researches/groups/group-007186-007f186b4a90_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-objdump/MachO/AArch64/aliases.s`
Purpose: checks AArch64 alias printing on Mach-O, specifically `mov w1, w2` versus `orr w1, wzr, w2`, and invalid option diagnostics. Important config is `--macho`, `-M no-aliases`, `--disassembler-options=no-aliases`, and the bad `-M unknown` case. Integration role is Mach-O disassembler-option handling; risk is CLI error-text drift.
