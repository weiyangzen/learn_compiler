# Research: sources/llvm-project/llvm/test/MC/AArch64/ilp32-diagnostics.s

Source group: `group-006752-45bc15958535`
Grouped report: `Docs/researches/groups/group-006752-45bc15958535_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/ilp32-diagnostics.s`
Purpose: documents relocation classes intentionally unsupported in AArch64 ILP32 mode. Important failures include 8-byte data relocations, absolute MOV relocations, 64-bit GOT/TLS loads, and AUTH relocations; integration is ILP32 target restriction enforcement, with risk of accidentally enabling LP64-only relocation kinds.
