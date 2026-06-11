# Research: sources/perfetto/src/trace_processor/storage/metadata.h

Source group: `group-007536-20a13822a9a8`
Grouped report: `Docs/researches/groups/group-007536-20a13822a9a8_research.md`

## `sources/perfetto/src/trace_processor/storage/metadata.h`
- Purpose: compile-time registry of metadata keys, scopes, key cardinalities, and value types used by trace storage/SQL metadata surfaces.
- Important symbols/configuration: macro lists `PERFETTO_TP_METADATA_SCOPES`, `PERFETTO_TP_METADATA`, `PERFETTO_TP_METADATA_KEY_TYPES`; enums `KeyType`, `Scope`, `KeyId`; arrays `kNames`, `kKeyTypes`, `kValueTypes`, `kScopes`, `kKeyTypeNames`, `kScopeNames`.
- Dependencies: `Variadic` type system and compiler pragmas to suppress variadic-macro warnings.
- Integration role: single-source-of-truth manifest from which code can map metadata IDs to names, types, and scope semantics.
- Risks: macro-driven registries are easy to extend consistently but hard to refactor safely; enum order is ABI-like inside the process because arrays are indexed by enum ordinal.
- Study notes: scope classification comments are important because merged multi-machine/multi-trace semantics are encoded here, not inferred dynamically.
