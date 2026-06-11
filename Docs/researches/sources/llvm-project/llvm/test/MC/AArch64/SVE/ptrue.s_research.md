# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/ptrue.s

Source group: `group-006734-8efbb228ad4d`
Grouped report: `Docs/researches/groups/group-006734-8efbb228ad4d_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ptrue.s`
Positive encoding/disassembly test for `ptrue`; key checks cover element widths `.b/.h/.s/.d`, omitted-pattern aliasing, named patterns (`pow2`, `vl*`, `mul3`, `mul4`, `all`), raw immediates `#14..#28`, feature gating (`sve or sme`), and unknown decoding when SVE is disabled. It depends on `llvm-mc`, `llvm-objdump`, and `FileCheck`, and serves as canonical coverage for encoding bytes plus assembler/disassembler normalization; risk is alias churn (`all` pretty-prints without an explicit pattern).
