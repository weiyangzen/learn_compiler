# Research: sources/llvm-project/llvm/test/MC/X86/AMX/x86-64-amx-tile-intel.s

Source group: `group-006950-d619a330aa71`
Grouped report: `Docs/researches/groups/group-006950-d619a330aa71_research.md`

## `sources/llvm-project/llvm/test/MC/X86/AMX/x86-64-amx-tile-intel.s`
Purpose: Intel-syntax mirror of the large AMX tile-instruction suite. Important content matches the AT&T file while validating Intel memory expressions, operand order, and pretty-printing for all tile control/load/store instructions. Risk: same broad encoding sensitivity plus Intel parser dependence. Study note: together with the AT&T file, it provides near-complete syntax parity coverage for AMX tile ops.
