# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/SkylakeClient/zero-idioms.s

Source group: `group-007147-4bcda01237f9`
Grouped report: `Docs/researches/groups/group-007147-4bcda01237f9_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/SkylakeClient/zero-idioms.s`
- Purpose: verifies renamer-based zero-idiom recognition on Skylake, including which patterns collapse to zero latency and zero resource pressure and which do not.
- Important configuration: `RUN: llvm-mca ... -mcpu=skylake -timeline -register-file-stats -iterations=1`. The file explicitly documents exceptions: no renamer zeroing for 8/16-bit GPRs, MMX, and `ANDN` variants. Checks cover instruction tables, register-file mappings, resource pressure, a full timeline, and average wait times.
- Dependencies/integration: depends on `llvm-mca`’s dependency-breaking logic, register-file accounting, and timeline rendering, not just raw scheduler tables. It validates front-end/renamer behavior modeling as much as backend port use.
- Risks: especially brittle because timeline glyphs, retire timing, and mapping counts are part of the oracle. Small internal changes in dependency-breaking or rename modeling can invalidate many lines. The comments also encode architectural intent, so silent drift between comments and checks would be misleading.
- Study notes: the file clearly contrasts true zero idioms (`sub/xor` on 32/64-bit GPRs, SIMD `xor`/`sub`/compare self-forms) against non-zero idioms (`andn*`, MMX cases). A key signal is latency `0` plus zero resource pressure and shortened timeline entries for the recognized cases.
