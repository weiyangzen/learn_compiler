# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2/umax-diagnostics.s

Source group: `group-006723-cd9b4ba0cad6`
Grouped report: `Docs/researches/groups/group-006723-cd9b4ba0cad6_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/umax-diagnostics.s`
- Purpose: negative tests for `umax`.
- Important symbols/config: simple `not llvm-mc` diagnostics harness.
- Covered failures: malformed destination/source vector lists, misaligned two-register list starts, invalid restricted scalar source register (`z0..z15` only), and wrong suffix on the restricted source register.
- Dependencies/integration: checks parser-side validation for three-operand vector-list max instructions.
- Risks: exact diagnostic strings may change; coverage is intentionally narrow.
- Study notes: `umax` shares the same structural validation pattern as `umin`, so this file is a near-mirror with different mnemonic.
