# Research: sources/llvm-project/llvm/test/MC/MachO/tbss.s

Source group: `group-006918-8120d75fa46c`
Grouped report: `Docs/researches/groups/group-006918-8120d75fa46c_research.md`

## `sources/llvm-project/llvm/test/MC/MachO/tbss.s`
Purpose: verifies `.tbss` creates a `__DATA,__thread_bss` section of type `ThreadLocalZerofill` with correct size/alignment and symbol values. `_a$tlv$init` starts at 0, `_b$tlv$init` at 8 due to the larger alignment. Study note: this is Mach-O thread-local zero-fill section coverage, not ELF TLS behavior.
