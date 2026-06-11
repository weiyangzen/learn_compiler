# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/armv9.5a-cpa.s

Source group: `group-006728-a7fd25e27aa4`
Grouped report: `Docs/researches/groups/group-006728-a7fd25e27aa4_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/armv9.5a-cpa.s`
Positive feature-gating and encoding coverage for CPA-on-SVE instructions `addpt`, `subpt`, `madpt`, and `mlapt`, requiring both `+sve` and `+cpa`. The multi-prefix `RUN` matrix is the key configuration here: it distinguishes missing-SVE from missing-CPA errors and checks unknown disassembly when either feature is removed.
