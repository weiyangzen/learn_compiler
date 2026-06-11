# Research: sources/llvm-project/llvm/test/MC/RISCV/pcrel-lo12-invalid.s

Source group: `group-006936-336761a217bf`
Grouped report: `Docs/researches/groups/group-006936-336761a217bf_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/pcrel-lo12-invalid.s`
Negative pairing test for `%pcrel_lo` without a corresponding `%pcrel_hi`. All three forms fail with the same error, so the file exists to guard the anchor-matching logic from silently binding to unrelated fixups.
