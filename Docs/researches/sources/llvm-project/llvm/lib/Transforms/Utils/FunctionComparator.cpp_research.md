# Research: sources/llvm-project/llvm/lib/Transforms/Utils/FunctionComparator.cpp

Source group: `group-006689-a5f6712949f7`
Grouped report: `Docs/researches/groups/group-006689-a5f6712949f7_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Utils/FunctionComparator.cpp`
- Purpose: implements deterministic structural comparison of LLVM functions/constants/types for `MergeFunctions`-style equivalence and ordering decisions.
- Important symbols: comparison helpers (`cmpNumbers`, `cmpTypes`, `cmpConstants`, `cmpValues`, `cmpOperations`, `cmpBasicBlocks`, `compareSignature`, `compare`), plus metadata/attribute/inline-asm/GEP-specific comparators.
- Dependencies/configuration: uses `DataLayout`, rich IR type/value hierarchy, metadata classes, attributes, operand bundles, atomic ordering, and `GlobalNumberState` via `GlobalNumbers`. `DEBUG_TYPE` is `functioncomparator`.
- Integration role: provides a total-ish ordering/equality check across functions, walking CFGs from entry blocks and pairing corresponding SSA values by discovery order (`sn_mapL/R`).
- Risks/limits: metadata handling is intentionally incomplete in places (`cmpMetadata` notes non-constant/non-string metadata is effectively ignored); unreachable blocks are ignored because traversal is CFG-reachable only; some equivalence relies on deterministic module/host properties like raw constant-data byte order.
- Study notes: pointer types in addrspace 0 are normalized via `DataLayout::getIntPtrType`; GEPs prefer byte-offset comparison when possible; comparisons treat constants, metadata-as-values, inline asm, globals, and basic blocks through specialized logic before falling back to serial-number pairing.
