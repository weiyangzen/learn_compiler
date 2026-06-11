# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/directive-arch.s

Source group: `group-006736-7fc6dee2d270`
Grouped report: `Docs/researches/groups/group-006736-7fc6dee2d270_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/directive-arch.s`
Positive `.arch` directive test showing feature enablement by architecture string. It verifies that individual SVE2-related extensions (`sve2-aes`, `sve2-sm4`, `ssve-bitperm`, `sve-bfscale`, etc.) are sufficient for their instructions and that directive parsing feeds the same MC feature gates as `-mattr`.
