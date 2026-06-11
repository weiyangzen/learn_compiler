# Research: sources/llvm-project/llvm/test/MC/MachO/bad-darwin-x86_64-32-bit-abs-addr.s

Source group: `group-006918-8120d75fa46c`
Grouped report: `Docs/researches/groups/group-006918-8120d75fa46c_research.md`

## `sources/llvm-project/llvm/test/MC/MachO/bad-darwin-x86_64-32-bit-abs-addr.s`
Purpose: negative x86_64 Darwin diagnostic for `mov $_f, %rsi`, which would require unsupported 32-bit absolute addressing in 64-bit mode. It protects a Mach-O target restriction rather than general x86 parsing. Risk: loosening this would silently emit invalid or non-Darwin-compatible code.
