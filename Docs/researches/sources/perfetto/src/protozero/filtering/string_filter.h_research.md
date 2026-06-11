# Research: sources/perfetto/src/protozero/filtering/string_filter.h

Source group: `group-007493-653779d4aadb`
Grouped report: `Docs/researches/groups/group-007493-653779d4aadb_research.md`

## `sources/perfetto/src/protozero/filtering/string_filter.h`
- Purpose: declares the string filtering engine, rule format, semantic-type bitmask, and public filtering API.
- Important symbols: `SemanticTypeMask` with `Unspecified()`, `FromWords`, `Set`, `IsSet`; `Policy` enum; `AddRule`; overloads of `MaybeFilter`.
- Configuration model: up to 128 semantic types via two `uint64_t` words; default rule mask matches only semantic type `0` (unspecified), not all strings.
- Integration role: runtime companion to bytecode-based field selection; `message_filter_config.cc` populates rules from trace config.
- Dependencies: regex abstraction, Perfetto logging/compiler macros, standard containers.
- Risks: `IsSet` returns `true` for semantic types beyond supported range as a safe-default “apply rule” choice; that avoids silent under-filtering but broadens rule application for unexpected types.
- Study notes: `matches_` is mutable scratch storage reused across calls to reduce allocations, so the type is not thread-safe unless externally synchronized.
