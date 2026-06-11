# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p2/fsqrt_z-diagnostics.s

Source group: `group-006742-2ae1bc7094f3`
Grouped report: `Docs/researches/groups/group-006742-2ae1bc7094f3_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p2/fsqrt_z-diagnostics.s`
Diagnostic coverage for predicated `fsqrt`, checking width compatibility, restricted predicates, and movprfx hazards. It follows the same unary FP `/z` validation pattern as `frecpx` and the `frint*` files.
