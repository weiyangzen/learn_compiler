# Research: sources/llvm-project/llvm/test/tools/llvm-objdump/X86/disassemble-align.s

Source group: `group-007186-007f186b4a90`
Grouped report: `Docs/researches/groups/group-007186-007f186b4a90_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-objdump/X86/disassemble-align.s`
Purpose: validates column alignment in x86 disassembly with and without raw bytes, including long instructions and `<unknown>`. Key instructions are `retq`, RIP-relative `movq`, `movabs`, `lwpval`, `lwpins`, and trailing `.word 0xffff`; tabs are normalized through `tr '\t' '|'`. Integration role is presentation/layout stability; risk is purely formatting brittleness.
