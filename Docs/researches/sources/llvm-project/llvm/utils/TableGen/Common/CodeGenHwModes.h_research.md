# Research: sources/llvm-project/llvm/utils/TableGen/Common/CodeGenHwModes.h

Source group: `group-007276-af21de270678`
Grouped report: `Docs/researches/groups/group-007276-af21de270678_research.md`

## `sources/llvm-project/llvm/utils/TableGen/Common/CodeGenHwModes.h`
Purpose: declarations for hardware-mode metadata used across TableGen common code.

Important symbols/configuration:
- `CodeGenHwModes::DefaultMode = 0` and `DefaultModeName`.
- `HwMode`: `Name` plus `Predicates`.
- `HwModeSelect`: vector of `(unsigned modeId, const Record *object)` pairs.
- `CodeGenHwModes`: lookup API for mode IDs, mode names, `HwModeSelect`s, and mode count.

Dependencies/integration role:
- Provides the basic abstraction layer used by `CodeGenDAGPatterns` and any other code that needs to resolve mode-parameterized records.
- Uses `DenseMap` for record-to-ID lookup and `std::map` for select tables.

Risks:
- `getMode()` asserts on `0`; callers must treat default mode separately.
- API exposes raw `Record *` references throughout, so lifetime is tied to the owning `RecordKeeper`.

Study notes:
- Small header, but semantically important: default mode is not just another element; it is a reserved sentinel.
- Read alongside the DAG-pattern type code to understand why many helpers special-case default-mode propagation.
