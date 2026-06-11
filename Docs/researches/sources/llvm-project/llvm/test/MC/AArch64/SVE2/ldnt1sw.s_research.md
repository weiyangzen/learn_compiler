# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/ldnt1sw.s

Source group: `group-006737-05ae7dc83b1c`
Grouped report: `Docs/researches/groups/group-006737-05ae7dc83b1c_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/ldnt1sw.s`
Purpose: positive shorthand/braced coverage for `ldnt1sw { z*.d }`, with omitted or explicit scalar offsets. Integration role is encoding and feature-gating regression coverage for the sign-extending word load. Study note: it is the simplest signed-widening non-temporal load because only one destination width exists.
