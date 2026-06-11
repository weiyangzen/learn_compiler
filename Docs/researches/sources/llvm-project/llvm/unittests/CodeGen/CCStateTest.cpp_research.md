# Research: sources/llvm-project/llvm/unittests/CodeGen/CCStateTest.cpp

Source group: `group-007231-bfd69e079a43`
Grouped report: `Docs/researches/groups/group-007231-bfd69e079a43_research.md`

## `sources/llvm-project/llvm/unittests/CodeGen/CCStateTest.cpp`
- Purpose: tests negative stack offset allocation behavior in `CCState`.
- Important symbols: `CCState Info(..., /*NegativeOffsets=*/true)`, repeated `AllocateStack`, `getStackSize`, `getAlignedCallFrameSize`.
- Dependencies: calling-convention lowering machinery and shared machine-function setup from `MFCommon.inc`.
- Integration role: protects stack slot placement rules for targets/ABIs that grow argument areas using negative offsets.
- Risks: only one mode is tested; positive-offset/default behavior is not covered here.
- Study notes: alignment effects are the whole point of the sequence; the offsets step by aligned boundaries, not just raw sizes.
