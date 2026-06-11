# Research: sources/llvm-project/llvm/utils/TableGen/Common/CodeGenHwModes.cpp

Source group: `group-007276-af21de270678`
Grouped report: `Docs/researches/groups/group-007276-af21de270678_research.md`

## `sources/llvm-project/llvm/utils/TableGen/Common/CodeGenHwModes.cpp`
Purpose: implementation of hardware-mode parsing used by instruction-selection/type-resolution code.

Important symbols/configuration:
- `CodeGenHwModes::DefaultModeName = "DefaultMode"`.
- `HwMode`: captures mode name plus predicate list from a `HwMode` record.
- `HwModeSelect`: zips `Modes` and `Objects` lists from a `HwModeSelect` record into `(mode-id, object)` pairs.
- `CodeGenHwModes`: builds mode ID tables and mode-select mappings from the `RecordKeeper`.

Dependencies/integration role:
- Consumed by DAG-pattern code to resolve `ValueTypeByHwMode`, register classes by mode, and HW-mode-specific pattern expansion.
- Uses `Record`/`RecordKeeper`, debug dumping, and TableGen error/assert infrastructure.

Risks:
- Mode IDs are positional (`Modes.size()` at insertion time), so record-collection order matters for stable numbering.
- Hard assertion limits mode count to 32.
- `HwModeSelect` assumes `Modes` and `Objects` are structurally aligned via `zip_equal`; malformed records fail hard.

Study notes:
- This file is intentionally small; its main value is enabling the much richer per-mode logic in DAG/type handling.
- Default mode is represented specially as ID `0` and excluded from the explicit `Modes` vector.
