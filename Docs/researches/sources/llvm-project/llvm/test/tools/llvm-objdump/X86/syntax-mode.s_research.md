# Research: sources/llvm-project/llvm/test/tools/llvm-objdump/X86/syntax-mode.s

Source group: `group-007186-007f186b4a90`
Grouped report: `Docs/researches/groups/group-007186-007f186b4a90_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-objdump/X86/syntax-mode.s`
Purpose: validates AT&T vs Intel syntax selection and precedence rules for `-M`, `--disassembler-options`, and internal `--x86-asm-syntax`. Important instructions are `movw`, `imull`, `leaq`, chosen for visible syntax differences. Integration role is option parsing and syntax formatter selection; risk is command-line precedence behavior.
