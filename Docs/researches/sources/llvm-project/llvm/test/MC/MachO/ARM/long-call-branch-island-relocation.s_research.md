# Research: sources/llvm-project/llvm/test/MC/MachO/ARM/long-call-branch-island-relocation.s

Source group: `group-006918-8120d75fa46c`
Grouped report: `Docs/researches/groups/group-006918-8120d75fa46c_research.md`

## `sources/llvm-project/llvm/test/MC/MachO/ARM/long-call-branch-island-relocation.s`
Purpose: ensures far Thumb `bl _foo` gets emitted as an external branch relocation so the linker can insert a branch island. The huge `.space 20000000` forces the call out of architectural range. Integration role: this is Darwin-specific long-branch ABI behavior, not mere relaxation.
