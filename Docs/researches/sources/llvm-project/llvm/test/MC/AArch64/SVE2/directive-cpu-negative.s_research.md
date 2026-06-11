# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/directive-cpu-negative.s

Source group: `group-006736-7fc6dee2d270`
Grouped report: `Docs/researches/groups/group-006736-7fc6dee2d270_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/directive-cpu-negative.s`
Negative `.cpu` feature-modifier test, combining base CPU `generic` with extension on/off toggles. It is notable for subtle requirement messages such as `sve or ssve-aes sve-aes` or `sve or sme2p1 sve-sha3`, so it guards both feature-state handling and user-facing diagnostics.
