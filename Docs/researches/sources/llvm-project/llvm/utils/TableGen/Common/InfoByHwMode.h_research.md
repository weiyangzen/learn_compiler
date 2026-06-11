# Research: sources/llvm-project/llvm/utils/TableGen/Common/InfoByHwMode.h

Source group: `group-007279-446a7b2f6b65`
Grouped report: `Docs/researches/groups/group-007279-446a7b2f6b65_research.md`

## `sources/llvm-project/llvm/utils/TableGen/Common/InfoByHwMode.h`
- Purpose: declares the generic `InfoByHwMode` container plus concrete per-mode wrappers used across instruction-selection TableGen code.
- Important symbols/configuration: `InfoByHwMode<InfoT>` owns a `std::map<unsigned, InfoT>` keyed by mode, supports default-mode fallback in `get()`, `makeSimple()`, and `union_modes`; concrete wrappers specialize for `MVT`, `RegSizeInfo`, `SubRegRange`, encoding records, register classes, and registers.
- Dependencies: `CodeGenHwModes`, `MachineValueType`, LLVM ADTs, and forward declarations for register-related codegen types.
- Integration role: provides the common API that lets backend code consume either per-mode or single-mode data uniformly.
- Risks: non-const `get()` mutates the map by materializing copied default entries for missing modes; several helpers assume default mode is stored first in the map. Callers that care about immutability or map size changes need to use the const path.
- Study notes: understand the template once; the concrete wrappers are mostly typed parsers layered on top.
