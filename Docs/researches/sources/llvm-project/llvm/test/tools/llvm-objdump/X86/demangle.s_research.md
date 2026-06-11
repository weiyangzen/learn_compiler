# Research: sources/llvm-project/llvm/test/tools/llvm-objdump/X86/demangle.s

Source group: `group-007186-007f186b4a90`
Grouped report: `Docs/researches/groups/group-007186-007f186b4a90_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-objdump/X86/demangle.s`
Purpose: checks `--demangle` affects symbol-table, relocation, and inline-disassembly relocation printing for x86_64 ELF. Important symbol is `_Z3foov`; the relocation to `_Z3foov@PLT` should print `foo()`. Integration role is demangler plumbing across multiple output modes; risk is exact relocation formatting.
