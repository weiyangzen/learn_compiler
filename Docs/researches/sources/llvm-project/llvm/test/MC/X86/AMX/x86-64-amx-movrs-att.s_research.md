# Research: sources/llvm-project/llvm/test/MC/X86/AMX/x86-64-amx-movrs-att.s

Source group: `group-006950-d619a330aa71`
Grouped report: `Docs/researches/groups/group-006950-d619a330aa71_research.md`

## `sources/llvm-project/llvm/test/MC/X86/AMX/x86-64-amx-movrs-att.s`
Purpose: AT&T-syntax encoding coverage for AMX `tileloaddrs`/`tileloaddrst1`, including EVEX-encoded high GPR forms. Important coverage spans large displacements, scaled indexed forms, base-less SIB, `r16`/`r17` extended registers, and explicit `{evex}` forcing. Risk: complex address encodings make this byte-sensitive and valuable. Study note: this is the best local example of LLVM’s new extended-register plus EVEX handling for AMX move-with-streaming forms.
