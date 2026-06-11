# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/ld1h-diagnostics.s

Source group: `group-006740-bc0d78a15891`
Grouped report: `Docs/researches/groups/group-006740-bc0d78a15891_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/ld1h-diagnostics.s`
Negative parser test for `ld1h`, matching the `ld1b/ld1d/ld1w` pattern: vector-list validation, PN counter restriction to `pn8..pn15`, required `/z`, and list-width-dependent immediate constraints.

Integration role: structured halfword load operand validation. Study note: register-offset addressing uses `lsl #1`, again reflecting element size.
