# Research: sources/llvm-project/llvm/test/MC/ARM/neon-vswp.s

Source group: `group-006909-b78c77b60b9a`
Grouped report: `Docs/researches/groups/group-006909-b78c77b60b9a_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/neon-vswp.s`
Minimal ARM-mode encoding check for `vswp d1, d2` and `vswp q1, q2` under Cortex-A8 Darwin. The file’s only important symbols are the two register-class variants and their exact encodings. Its role is narrow but useful: it pins scalar-vs-quad register-class selection for a simple NEON permutation instruction with low maintenance risk.
