# Research: sources/llvm-project/llvm/test/tools/llvm-objdump/ELF/ARM/reg-names.s

Source group: `group-007186-007f186b4a90`
Grouped report: `Docs/researches/groups/group-007186-007f186b4a90_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-objdump/ELF/ARM/reg-names.s`
Purpose: checks ARM register-name style switching via `-M`/`--disassembler-options`, including precedence and flexible syntax spellings. The only instruction is `add r13, r14, r15`, which should print as `sp, lr, pc` in std mode and raw register numbers in raw mode; an invalid option must error. Integration role is CLI option parsing plus disassembler formatting; risk is mostly command-line parsing regressions rather than decoding.
