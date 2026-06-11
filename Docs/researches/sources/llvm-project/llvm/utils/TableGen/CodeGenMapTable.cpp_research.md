# Research: sources/llvm-project/llvm/utils/TableGen/CodeGenMapTable.cpp

Source group: `group-007275-3adde85a161a`
Grouped report: `Docs/researches/groups/group-007275-3adde85a161a_research.md`

## `sources/llvm-project/llvm/utils/TableGen/CodeGenMapTable.cpp`
- Purpose: Implements `EmitMapTable`, generating instruction-relation lookup tables from declarative `InstrMapping` records.
- Important symbols: `InstrMap` parses mapping metadata (`FilterClass`, `RowFields`, `ColFields`, `KeyCol`, `ValueCols`). `MapTableEmitter` builds `RowInstrMap`, identifies key instructions, resolves column matches, emits enums, binary-search tables, and query functions.
- Configuration/logic: `RowFields` define row grouping, `ColFields` define column discriminators, `KeyCol` identifies source/key instructions, and `ValueCols` list requested related forms. Generated lookup functions return related opcodes or `-1`.
- Dependencies: Consumes `CodeGenTarget`, `CodeGenInstruction`, `RecordKeeper`, `Record`, `Init`, `ListInit`, plus support helpers like `IfDefEmitter` and `NamespaceEmitter`. Sorting/order for emitted tables follows `Target.getInstructions()`, so binary search depends on that sequence being opcode-ordered.
- Integration role: Produces instruction-rewrite/query helpers in `XXXGenInstrInfo.inc`, enabling target code to map between related opcodes such as unpredicated and predicated forms.
- Risks: Matching is string/value based through `getAsUnquotedString()`, so correctness depends on normalized field rendering. Multiple matches for a row/column are fatal. Missing row-field values or malformed `ValueCols` shape are also fatal. Null column matches are allowed and emitted as `INSTRUCTION_LIST_END`, so callers must tolerate sparse relations.
- Study notes: `emitEnums` aggregates column-field values across all `InstrMapping` records, creating shared enums like `PredSense_true`; this means independently defined mappings still contribute to a common enum namespace.
