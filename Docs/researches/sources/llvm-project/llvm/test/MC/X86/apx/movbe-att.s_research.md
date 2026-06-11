# Research: sources/llvm-project/llvm/test/MC/X86/apx/movbe-att.s

Source group: `group-006963-c4429b6936b4`
Grouped report: `Docs/researches/groups/group-006963-c4429b6936b4_research.md`

## `sources/llvm-project/llvm/test/MC/X86/apx/movbe-att.s`
Broad AT&T test for `movbe{w,l,q}` across reg↔reg, reg→mem, and mem→reg, with explicit `{evex}` low-register cases plus APX extended-register/address cases and i386 rejection. It is a solid integration test for operand-direction encoding and extended addressing, but it still only covers positive encoding paths.
