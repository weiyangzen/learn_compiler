# Research: sources/perfetto/src/trace_processor/importers/proto/v8_tracker.cc

Source group: `group-007517-f3a9fee2ed60`
Grouped report: `Docs/researches/groups/group-007517-f3a9fee2ed60_research.md`

## `sources/perfetto/src/trace_processor/importers/proto/v8_tracker.cc`
Purpose: owns durable V8 modeling: isolates, scripts, functions, code ranges, JIT caches, and code-load/move insertion into storage tables. It bridges V8 protobuf semantics onto generic JIT-tracking infrastructure.

Important symbols/configuration: helper functions normalize enum values to strings and classify JS code as interpreted/native. `InternIsolate` rejects isolates without code ranges; `GetIsolateCodeRanges` splits heap code from optional embedded blob; `CreateJitCaches`/`GetOrCreateSharedJitCaches` allocate `JitCache` objects; `AddJsCode`, `AddInternalCode`, `AddWasmCode`, `AddRegExpCode`, and `MoveCode` write tables and/or load code into caches. Dependencies: `JitTracker`, `MappingTracker`, `ProcessTracker`, encoding utils, V8/JIT tables. Risks/study notes: interpreted JS without native frames is stored as base64 bytecode only; shared-code-range validation uses `PERFETTO_CHECK`, so inconsistent repeated isolate metadata would hard-fail.
