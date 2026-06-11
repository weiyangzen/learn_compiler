# Research: sources/llvm-project/llvm/unittests/CodeGen/GlobalISel/LegalizerTest.cpp

Source group: `group-007233-eef51c251255`
Grouped report: `Docs/researches/groups/group-007233-eef51c251255_research.md`

## `sources/llvm-project/llvm/unittests/CodeGen/GlobalISel/LegalizerTest.cpp`
- Purpose: end-to-end tests of the full `Legalizer::legalizeMachineFunction` driver, with emphasis on artifact combination and order-independence rather than isolated helper rewrites.
- Important symbols/configuration: custom `ALegalizer` via `DefineLegalizerInfo`, `LostDebugLocObserver`, `GISelValueTracking`, `Legalizer::MFResult`, and the local `isNullMIPtr` assertion helper that prints the failing instruction if legalization stops.
- Coverage visible here: one basic vector-load scalarization case and two artifact-combining regressions where `G_UNMERGE_VALUES`, `G_ANYEXT`/`G_ZEXT`/`G_SEXT`, copies, and rebuilds must collapse correctly after legalization.
- Dependencies/integration: exercises the interaction of legality tables, the legalizer worklists, artifact-combine logic, debug-location observer plumbing, and value tracking. This is the closest file here to “driver behavior under realistic MIR.”
- Risks: coverage is narrow and heavily focused on a specific failure mode: artifacts created in one order but only combinable after earlier artifacts are removed. It will not catch many opcode-specific legalization bugs that the helper tests cover.
- Study notes: the long comment in `UnorderedArtifactCombiningTest` is the key design note. It documents the intended worklist invariant: when an artifact-combine shortens a def-use chain, affected artifacts must be requeued so legalization can continue to convergence.
