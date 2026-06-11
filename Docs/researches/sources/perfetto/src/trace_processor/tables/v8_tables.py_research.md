# Research: sources/perfetto/src/trace_processor/tables/v8_tables.py

Source group: `group-007537-e6adf2c8c22a`
Grouped report: `Docs/researches/groups/group-007537-e6adf2c8c22a_research.md`

## `sources/perfetto/src/trace_processor/tables/v8_tables.py`
Purpose: WIP schema for V8 engine runtime objects, scripts, functions, and generated code. Important symbols: `V8_ISOLATE`, JS/WASM script tables, `V8_JS_FUNCTION`, and code tables for JS, internal V8, WASM, and regexp code; `V8_JS_CODE` optionally links to `JIT_CODE_TABLE` for non-IGNITION tiers, while bytecode is stored as base64 for IGNITION. Dependencies: strongly tied to JIT tables and intra-module isolate/script/function IDs. Integration role: extends generic JIT support with V8-specific semantic layers so generated code can be attributed back to scripts/functions/isolates. Risks/study notes: file-level warning says schema is unstable; several docs are blank, and storing raw source/wire bytes/base64 payloads may be expensive for large traces.
