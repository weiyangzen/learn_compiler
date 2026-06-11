# Research: sources/perfetto/src/trace_processor/importers/common/jit_cache.cc

Source group: `group-007504-e24be2ffc129`
Grouped report: `Docs/researches/groups/group-007504-e24be2ffc129_research.md`

## `sources/perfetto/src/trace_processor/importers/common/jit_cache.cc`
Implements a per-VM JIT code cache that stores code blobs in `JitCodeTable`, optional source-location symbols in `SymbolTable`, and creates stack frames lazily when sampled PCs land inside a live JIT range. Key behaviors: `LoadCode` inserts code and tombstones overlapped prior entries via `estimated_delete_ts`, `MoveCode` relocates an existing function range, `InternFrame` resolves to jitted or synthetic “unknown” frames, and `CreateMapping` synthesizes a user mapping when needed. Dependencies include `MappingTracker`, `StackProfileTracker`, `StatsTracker`, `AddressRangeMap`, and base64 encoding for native code persistence. Risks: callers must only move known ranges (`Find` result is assumed valid), overlap handling is destructive by timestamp only, and storing full native code as base64 can inflate memory/storage.
