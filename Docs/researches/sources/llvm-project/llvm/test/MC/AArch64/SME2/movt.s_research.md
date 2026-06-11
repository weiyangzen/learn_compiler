# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2/movt.s

Source group: `group-006719-6f8b15de8ebf`
Grouped report: `Docs/researches/groups/group-006719-6f8b15de8ebf_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/movt.s`
- Purpose: positive encoding/disassembly test for `movt` in both directions between general-purpose `x` registers and `zt0[index]`.
- Important symbols/configuration: same multi-stage `RUN` pattern as other positive MC tests; cases cover low/high GPRs plus `xzr`, and tuple indices `0`, `40`, `48`, `56`, with exact encodings and unknown-op fallback checks.
- Dependencies: SME2 AArch64 MC support for `movt`, tuple register `zt0`, the fixed index granularity of 8, and object/disassembler pipelines.
- Integration role: defines the accepted printed syntax and opcode bytes for `movt`, and verifies the assembler/disassembler round-trip under SME2 gating.
- Risks: coverage is directional but not exhaustive across all legal indices/registers; however, it samples the index field well enough to catch bit-placement regressions.
- Study notes: compare paired load/store-style forms (`x <- zt0[idx]` vs `zt0[idx] <- x`) to see that the major opcode changes while register/index field placement stays aligned.
