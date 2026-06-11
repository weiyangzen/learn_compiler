# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver3/resources-fsgsbase.s

Source group: `group-007167-ecdd0182365b`
Grouped report: `Docs/researches/groups/group-007167-ecdd0182365b_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver3/resources-fsgsbase.s`
- Purpose: models FS/GS base read/write instructions as special high-cost side-effectful operations on Zen 3.
- Important configuration: covers `rdfsbase`, `rdgsbase`, `wrfsbase`, and `wrgsbase` in 32-bit and 64-bit forms. All are marked `MayLoad`, `MayStore`, and `HasSideEffects (U)`.
- Important symbols/data: every instruction is modeled identically at `100` uOps, latency `100`, reciprocal throughput `25.00`; resource pressure is spread evenly as `25.00` across all four integer ALUs.
- Dependencies/integration: guards special privileged/system-style instruction handling in llvm-mca’s Znver3 tables rather than ordinary datapath scheduling.
- Risks: these numbers are obviously synthetic/coarse from the test’s perspective and may reflect conservative modeling rather than measured execution detail; any backend policy change here will cause large visible diffs.
- Study notes: this file is useful mainly as a reminder that llvm-mca treats FS/GS base manipulation as expensive side-effectful ops, not as normal register moves.
