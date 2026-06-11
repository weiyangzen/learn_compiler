# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/ld1sb-diagnostics.s

Source group: `group-006731-aa2e3efe2fb2`
Grouped report: `Docs/researches/groups/group-006731-aa2e3efe2fb2_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ld1sb-diagnostics.s`
Purpose: extensive negative coverage for sign-extending `ld1sb` gather/load forms. Important checks reject `.b` destinations, enforce `mul vl` range `[-8,7]`, restricted predicates, single-register vector lists, scalar+scalar address syntax without shift, scalar+vector gather constraints (`uxtw/sxtw` only for `.s/.d` forms), vector-base immediate range `[0,31]`, and MOVPRFX incompatibility. Integration role: parser reference for sign-extending byte loads across widening/gather forms. Risks/study notes: structurally mirrors `ld1b-diagnostics.s`, but the destination-width rules and sign-extension semantics are the key differences.
