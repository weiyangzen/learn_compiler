# Research: sources/llvm-project/llvm/test/MC/Mips/macro-drem.s

Source group: `group-006921-9368bda890ca`
Grouped report: `Docs/researches/groups/group-006921-9368bda890ca_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/macro-drem.s`
- Purpose/config/deps/integration: Signed 64-bit remainder macro test on little-endian `mips64el`, with and without trap mode. It lowers through `ddiv`, guards zero divisors by `bne`+`break` or `teq`, reads the remainder with `mfhi`, and special-cases divisor constants `0`, `1`, and `-1` to direct zeroing.
- Risks/study notes: The file duplicates many operand-shape variants, which is good for macro spelling coverage but noisy for maintenance. Compare it with `macro-ddiv.s`: both share divide skeletons, but `drem` validates the `mfhi` result path and remainder-specific constant folds.
