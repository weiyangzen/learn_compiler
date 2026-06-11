# Research: sources/perfetto/ui/src/base/json_utils.ts

Source group: `group-007573-fa8be93f2187`
Grouped report: `Docs/researches/groups/group-007573-fa8be93f2187_research.md`

## `sources/perfetto/ui/src/base/json_utils.ts`
- Purpose: JSON stringify/parse helpers with bigint-aware behavior.
- Important symbols: `stringifyJsonWithBigints`, `parseJsonWithBigints`, internal `parseJson`.
- Dependencies: native JSON APIs only.
- Integration role: serializing trace/debug objects containing BigInts without crashing `JSON.stringify`.
- Risks: stringify encodes bigints as strings, so round-trip type fidelity is not preserved unless custom parsing is used. `parseJsonWithBigints` depends on the nonstandard reviver `context.source` capability, while the comment notes TS typings lag it.
- Study notes: parser attempts `BigInt(context.source)` for every numeric token, preserving integer lexemes like large literals but falling back for floats.
