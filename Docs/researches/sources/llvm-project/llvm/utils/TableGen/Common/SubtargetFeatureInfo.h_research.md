# Research: sources/llvm-project/llvm/utils/TableGen/Common/SubtargetFeatureInfo.h

Source group: `group-007279-446a7b2f6b65`
Grouped report: `Docs/researches/groups/group-007279-446a7b2f6b65_research.md`

## `sources/llvm-project/llvm/utils/TableGen/Common/SubtargetFeatureInfo.h`
- Purpose: declares the subtarget-feature metadata structure and code-emission helpers.
- Important symbols/configuration: `SubtargetFeatureInfo` stores `TheDef` and assigned `Index`, derives enum names/bit names, exposes `mustRecomputePerFunction()`, and provides the static emitters used throughout TableGen backends.
- Dependencies: `Record`, `StringRef`, `LessRecordByID`, and STL containers.
- Integration role: the canonical description of “a predicate feature that participates in instruction matching,” plus the utility API for generating feature enums, tables, and runtime checks.
- Risks: feature indices are externally significant once emitted into generated tables; callers must preserve deterministic enumeration order from `getAll()` and subsequent maps.
- Study notes: this header is the feature-bitset contract that GlobalISel executor emission builds on.
