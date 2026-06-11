# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/udivr-diagnostics.s

Source group: `group-006735-ff3f3e0459c3`
Grouped report: `Docs/researches/groups/group-006735-ff3f3e0459c3_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/udivr-diagnostics.s`
Negative counterpart for reverse unsigned divide `udivr`, with the same width restrictions, tied-destination rule, and predicate validation as `udiv-diagnostics.s`. This file mostly ensures the reverse variant shares the same front-end legality envelope.
