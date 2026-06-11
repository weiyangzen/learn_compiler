# Research: sources/llvm-project/llvm/test/MC/VE/CMP.s

Source group: `group-006949-04ff1493ee7a`
Grouped report: `Docs/researches/groups/group-006949-04ff1493ee7a_research.md`

## `sources/llvm-project/llvm/test/MC/VE/CMP.s`
Scalar compare family test: unsigned compare and signed compare with `.sx/.zx` widening variants. Dependencies are parser aliasing and encoder selection; role is equivalent to `ADD.s` but for compare opcodes. Study note: this file shows the common VE pattern where widening mode changes a single opcode field.
