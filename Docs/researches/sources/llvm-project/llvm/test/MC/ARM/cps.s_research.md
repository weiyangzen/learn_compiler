# Research: sources/llvm-project/llvm/test/MC/ARM/cps.s

Source group: `group-006904-9940c102c07f`
Grouped report: `Docs/researches/groups/group-006904-9940c102c07f_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/cps.s`
- Purpose: architecture-sensitive test for `cps`/`cpsie` encodings and diagnostics across Thumb variants.
- Important symbols/config: positive runs for `thumbv6t2`, `thumbv7a/r`, `thumbv8a`; negative runs for `thumbv7m` and `thumbv6`; instructions `cpsie f`, `cpsie i, #3`, `cps #0`.
- Dependencies/integration: checks feature gating (`thumb2`, `arm-mode`) and M-class semantic restrictions, plus exact encodings where valid.
- Risks/study notes: one file mixes encoding checks with multi-candidate diagnostic notes; helpful when debugging matcher selection for instructions legal in some Thumb subsets but not others.
