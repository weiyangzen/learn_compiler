# Research: sources/llvm-project/llvm/utils/TableGen/Common/InfoByHwMode.cpp

Source group: `group-007279-446a7b2f6b65`
Grouped report: `Docs/researches/groups/group-007279-446a7b2f6b65_research.md`

## `sources/llvm-project/llvm/utils/TableGen/Common/InfoByHwMode.cpp`
- Purpose: implements hardware-mode-parameterized wrappers for value types, register sizing, register classes, subregister ranges, encodings, and registers.
- Important symbols/configuration: `getModeName` prints `*` for default mode; `ValueTypeByHwMode` parses `HwModeSelect` records and pointer address spaces; `RegSizeInfoByHwMode`, `RegClassByHwMode`, `SubRegRangeByHwMode`, `EncodingInfoByHwMode`, and `RegisterByHwMode` lift record data into per-mode maps with validation.
- Dependencies: `InfoByHwMode.h`, `CodeGenRegisters`, `CodeGenTarget`, `Record`, `MVT`, and diagnostics.
- Integration role: shared utility layer for TableGen backends needing to interpret target descriptions that vary by `HwMode`. It normalizes mode selection and performs consistency checks early.
- Risks: many comparisons only inspect one representative mode after assuming normalized/default behavior; duplicate mode entries are fatal. `RegisterByHwMode` validates register membership against a possibly mode-varying register class and will hard-fail on mismatches.
- Study notes: focus on constructor behavior; most logic is “parse once, validate hard, then behave like a map with default fallback.”
