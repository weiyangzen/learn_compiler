# Research: sources/llvm-project/llvm/test/MC/X86/AMX/x86-64-amx-movrs-intel.s

Source group: `group-006950-d619a330aa71`
Grouped report: `Docs/researches/groups/group-006950-d619a330aa71_research.md`

## `sources/llvm-project/llvm/test/MC/X86/AMX/x86-64-amx-movrs-intel.s`
Purpose: Intel-syntax mirror for the AMX `tileloaddrs`/`tileloaddrst1` coverage. Important forms match the AT&T file but use Intel memory syntax and explicit `{evex}` cases. Risk: same encoder brittleness as the AT&T file, plus syntax parsing. Study note: compare the two files when diagnosing address-expression parsing differences rather than byte generation.
