# Research: sources/llvm-project/llvm/test/MC/AArch64/armv9.7a-mpamv2.s

Source group: `group-006749-48671b353749`
Grouped report: `Docs/researches/groups/group-006749-48671b353749_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/armv9.7a-mpamv2.s`
- Purpose: regression for Armv9.7-A `FEAT_MPAMV2` register access.
- Important symbols/configuration: only `MPAMCTL_EL1`, `MPAMCTL_EL12`, `MPAMCTL_EL2`, `MPAMCTL_EL3` via `msr`/`mrs`; no `CHECK-UNKNOWN` or feature-disable case.
- Dependencies: standard `llvm-mc` assembly and round-trip disassembly pipeline, plus object disassembly with printed instruction names.
- Integration role: locks in exact op encodings for the MPAM control register family across exception levels.
- Risks/study notes: narrow register-only coverage; no invalid forms, no feature gating assertions, and no canonicalization edge cases.
