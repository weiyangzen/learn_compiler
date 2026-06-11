# Research: sources/llvm-project/llvm/test/ExecutionEngine/JITLink/ppc64/ppc64_reloc.s

Source group: `group-006710-9b439c24c2fa`
Grouped report: `Docs/researches/groups/group-006710-9b439c24c2fa_research.md`

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/ppc64/ppc64_reloc.s`
Purpose: checks PPC64 branch relocation semantics, specifically that `bl` retains LK=1 and `b` retains LK=0 after JITLink fixup. `func` sets up TOC/ABIv2 state, calls external `foo` with both branch forms, and the checks read instruction bits directly. Dependency is the extra PPC64 module providing `foo`; integration role is validating opcode-bit preservation during relocation. Risk: no branch-target value check beyond opcode flag semantics.
