# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2p2/umop4a-64.s

Source group: `group-006728-a7fd25e27aa4`
Grouped report: `Docs/researches/groups/group-006728-a7fd25e27aa4_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2p2/umop4a-64.s`
Positive encoding/round-trip coverage for `umop4a` into `za?.d`, requiring both `+sme-mop4` and `+sme-i16i64`. Important configuration is the dual feature gate and the same four-source-shape matrix as the 32-bit accumulate file; study note: this file isolates the `.d` form’s different opcode space while keeping operand-encoding patterns comparable.
