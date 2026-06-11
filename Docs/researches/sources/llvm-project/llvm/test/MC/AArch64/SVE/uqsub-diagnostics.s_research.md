# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/uqsub-diagnostics.s

Source group: `group-006736-7fc6dee2d270`
Grouped report: `Docs/researches/groups/group-006736-7fc6dee2d270_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/uqsub-diagnostics.s`
Negative test for saturating unsigned subtract over vectors, covering register existence, kind/width mismatches, immediate encoding rules (byte immediates vs shifted 8-bit forms), and MOVPRFX unpredictability. It depends on both vector-register parser rules and immediate-shape validation that varies by element width.
