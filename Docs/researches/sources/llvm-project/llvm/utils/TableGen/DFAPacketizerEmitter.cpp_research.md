# Research: sources/llvm-project/llvm/utils/TableGen/DFAPacketizerEmitter.cpp

Source group: `group-007281-aceabbfa3d1b`
Grouped report: `Docs/researches/groups/group-007281-aceabbfa3d1b_research.md`

## `sources/llvm-project/llvm/utils/TableGen/DFAPacketizerEmitter.cpp`
- Purpose: builds per-target DFA packetizer tables for VLIW scheduling/resource tracking from itinerary data.
- Key model:
  - Resources are encoded as a 64-bit bitmask (`DFA_MAX_RESOURCES = 64`).
  - `ScheduleClass` ties an itinerary/model-local class index to a uniqued `ResourceVector` of stage requirements.
  - `FUNameToBitsMap` maps functional unit names to bits; `ComboBitToBitsMap` expands combo-resource pseudo-units to the bitset they imply.
- Main collection steps:
  - `collectAllFuncUnits` scans processor itinerary defs and assigns one bit per FU.
  - `collectAllComboFuncs` resolves `ComboFuncUnits` records into expanded masks.
  - `getResourcesForItinerary` turns itinerary stage/unit lists into conjunctive resource requirements.
  - `createScheduleClasses` interns resource vectors into `UniqueResources`.
- DFA construction:
  - `emitForItineraries` groups processor models by `PacketizerNamespace`, emits schedule-class-to-resource tables, then uses a worklist of NFA resource states.
  - `ApplyInsnClass` explores all possible stage-to-resource assignments, including combo-unit constraints.
  - `canApplyInsnClass` is an early conservative filter.
  - Each unique resource vector becomes a DFA action ID via `UniqueResources.idFor(Resources)`, and `DfaEmitter` determinizes the resulting NFA.
- Generated integration points:
  - Emits `ResourceIndices`, `ProcResourceIndexStart`, and `GetResourceIndex`.
  - Emits DFA tables under `TargetName + DFAName`.
  - Generates `TargetGenSubtargetInfo::create<DFAName>DFAPacketizer`, constructing `Automaton<uint64_t>` and `DFAPacketizer`.
- Dependencies: `CodeGenTarget`, `CodeGenSchedModels`, TableGen records, `DFAEmitter`, and LLVM support containers.
- Risks:
  - `FUNameToBitsMap` is reused across emitted namespaces without local reset; correctness relies on global FU naming and intended cumulative behavior.
  - 64-resource hard cap is enforced with `assert`, so oversized targets fail only in assert-enabled builds.
  - `GetResourceIndex` assumes `ProcIdToProcResourceIdxTable` is searchable by `lower_bound` and that the queried `ProcID` exists.
- Study notes: the NFA state here is “currently occupied resources”; the DFA action is “schedule class/resource requirement ID”.
