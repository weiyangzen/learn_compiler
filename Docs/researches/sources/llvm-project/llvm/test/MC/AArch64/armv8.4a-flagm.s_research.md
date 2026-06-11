# Research: sources/llvm-project/llvm/test/MC/AArch64/armv8.4a-flagm.s

Source group: `group-006747-ca5413b80601`
Grouped report: `Docs/researches/groups/group-006747-ca5413b80601_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/armv8.4a-flagm.s`
Minimal smoke test for the standalone `flagm` feature bit using `cfinv`. It proves `llvm-mc` accepts the instruction and emits the expected opcode when only `-mattr=+flagm` is enabled. Study note: this is narrower than `armv8.4a-flag.s` and exists to isolate subtarget-feature enablement.
