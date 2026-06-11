# Research: sources/llvm-project/llvm/test/MC/X86/cmpccxadd-intel.s

Source group: `group-006983-39f8604b52ff`
Grouped report: `Docs/researches/groups/group-006983-39f8604b52ff_research.md`

## `sources/llvm-project/llvm/test/MC/X86/cmpccxadd-intel.s`
Purpose: Intel-syntax full encoding matrix for `cmpccxadd`. Important symbols/config: dword/qword memory sizes, many condition-code mnemonics, many addressing forms, and both 32-bit and 64-bit register tuples. Integration role: complements the AT&T file by validating Intel operand order, size keywords, and encoder agreement on the same opcodes; risk/study note: like the AT&T version, this is encoding-heavy and semantic-light.
