# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/ldnt1d.s

Source group: `group-006737-05ae7dc83b1c`
Grouped report: `Docs/researches/groups/group-006737-05ae7dc83b1c_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/ldnt1d.s`
Purpose: positive tests for `ldnt1d` with and without explicit braces, and with omitted vs explicit `x0/xzr` offsets. Standard SVE2-only gating and unknown fallback are enforced. Integration role is opcode and syntax coverage for the non-temporal 64-bit gather load. Study note: as with `ldnt1b.s`, objdump normalizes the no-offset `xzr` case to `[z31.d]`.
