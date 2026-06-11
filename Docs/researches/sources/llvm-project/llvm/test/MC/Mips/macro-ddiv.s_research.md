# Research: sources/llvm-project/llvm/test/MC/Mips/macro-ddiv.s

Source group: `group-006921-9368bda890ca`
Grouped report: `Docs/researches/groups/group-006921-9368bda890ca_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/macro-ddiv.s`
- Purpose/config/deps/integration: Exhaustive signed 64-bit divide macro test for `mips64r2`, with and without `-mattr=+use-tcc-in-div`. It covers 2-operand and 3-operand forms, special cases for `0/1/-1`, many immediate loaders, zero-divisor protection (`bne`+`break` vs `teq`), and result extraction through `mflo`.
- Risks/study notes: The expansion is tightly bound to temp register `$1`, label creation, and the trap-mode policy, so implementation refactors will ripple widely. Study it alongside `macro-ddivu.s` to separate signed-only optimizations like `dneg` from shared divide skeletons.
