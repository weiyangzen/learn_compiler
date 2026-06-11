# Research: sources/llvm-project/llvm/test/ExecutionEngine/RuntimeDyld/PowerPC/ppc64_reloc.s

Source group: `group-006710-9b439c24c2fa`
Grouped report: `Docs/researches/groups/group-006710-9b439c24c2fa_research.md`

## `sources/llvm-project/llvm/test/ExecutionEngine/RuntimeDyld/PowerPC/ppc64_reloc.s`
Purpose: PPC64 RuntimeDyld test for preserving branch LK flag on `bl` vs `b`, run in both little- and big-endian modes. `func` is a TOC-using caller to `foo`, and checks read instruction bit 0 at `call_bl` and `call_b`. Integration role: parity with the JITLink version for RuntimeDyld. Risk: only opcode-bit semantics are checked.
