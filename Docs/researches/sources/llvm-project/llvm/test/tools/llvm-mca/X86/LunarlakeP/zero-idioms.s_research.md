# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/LunarlakeP/zero-idioms.s

Source group: `group-007130-ebd0ba8761c6`
Grouped report: `Docs/researches/groups/group-007130-ebd0ba8761c6_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/LunarlakeP/zero-idioms.s`
- Purpose: validates zero-idiom handling and rename/scheduler behavior on Lunarlake P rather than just raw instruction costs.
- Important configuration: `RUN` adds `-timeline -register-file-stats -iterations=1`; comments document older SKL limitations for 8/16-bit GPRs, MMX, and `ANDN` forms, framing this as a zeroing/renamer behavior study.
- Important symbols/data: mixes self-zeroing scalar, MMX, SSE, and AVX instructions (`sub`, `xor`, `psub*`, `pcmpgt*`, `andn*`, `xor*`), including same-register and different-destination forms; checks cover totals, per-instruction tables, register-file mappings, resource pressure, timeline rows, and average wait times.
- Dependencies: depends on `llvm-mca` modeling register renaming, false-dependency breaking, and timeline visualization, not just issue/latency tables.
- Integration role: catches regressions where an instruction still has the right nominal latency/uOps but loses special zero-idiom treatment in rename or scoreboard logic.
- Risks/study notes: this file is more brittle than plain `-instruction-tables` tests because timing layout, wait accounting, and register-mapping counts can shift with seemingly unrelated MCA implementation changes. The interesting comparison is same-source/dest vs alternate-dest encodings, especially for `vpxor`/`vxor*` and `vpandn`/`vandn*`.
