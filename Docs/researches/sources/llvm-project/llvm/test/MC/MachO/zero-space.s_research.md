# Research: sources/llvm-project/llvm/test/MC/MachO/zero-space.s

Source group: `group-006919-94d5407765a3`
Grouped report: `Docs/researches/groups/group-006919-94d5407765a3_research.md`

## `sources/llvm-project/llvm/test/MC/MachO/zero-space.s`
Purpose: proves `.space` and `.zero` both emit real zero bytes in a regular section rather than zerofill metadata. Important symbols/configuration: `__const`, `.p2align 6`, `64 + 64` bytes at label `Lzero`. Integration role: covers data-emission semantics for two commonly conflated directives; risk is accidentally lowering them to Mach-O zerofill sections.
