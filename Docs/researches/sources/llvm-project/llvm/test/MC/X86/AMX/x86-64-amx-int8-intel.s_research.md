# Research: sources/llvm-project/llvm/test/MC/X86/AMX/x86-64-amx-int8-intel.s

Source group: `group-006950-d619a330aa71`
Grouped report: `Docs/researches/groups/group-006950-d619a330aa71_research.md`

## `sources/llvm-project/llvm/test/MC/X86/AMX/x86-64-amx-int8-intel.s`
Purpose: Intel-syntax mirror of the AMX int8 encoding matrix. Important content is the same four instructions with Intel operand order and matching bytes. Risk: mostly syntax-parity coverage. Study note: useful when checking that Intel parser handling did not diverge from AT&T for repeated ternary AMX ops.
