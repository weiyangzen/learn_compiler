# Research: sources/lttng-tools/src/bin/lttng-sessiond/channel-memory-types.hpp

Source group: `group-007316-930a3a60eae5`
Grouped report: `Docs/researches/groups/group-007316-930a3a60eae5_research.md`

## `sources/lttng-tools/src/bin/lttng-sessiond/channel-memory-types.hpp`
- Purpose: provides typed result structures for channel memory usage and reclamation commands.
- Important symbols: `stream_group_owner` distinguishes per-process/per-user/system plus ABI bitness; `stream_identifier` optionally carries `cpu_id`; usage/reclamation result structs group per-stream entries; `reclaim_channel_memory_result` adds async completion token; completion/cancellation callback typedefs are declared.
- Dependencies: optional, chrono/function/vector, and `ust-application-abi.hpp`.
- Integration role: these are command-layer DTOs used to report channel memory usage and reclamation outcomes back through sessiond APIs.
- Risks and study notes: `SYSTEM` is explicitly unused for now; formatter support only covers owner type and stream identifier. The comments indicate physical vs logical size semantics and async token tracking matter for consumers of these types.
