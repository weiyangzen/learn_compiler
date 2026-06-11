# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/and-diagnostics.s

Source group: `group-006728-a7fd25e27aa4`
Grouped report: `Docs/researches/groups/group-006728-a7fd25e27aa4_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/and-diagnostics.s`
Negative test for `and` across logical-immediate, vector, predicated-vector, and predicate-result forms; it locks logical-immediate encodability, tied-destination rules, width agreement, predicate range, `.b`-only predicate-register forms, zeroing-only predicate behavior, and movprfx restrictions. This file is notable because it covers both vector and predicate namespaces in one mnemonic family.
