# Research: sources/perfetto/protos/perfetto/trace/chrome/BUILD.gn

Source group: `group-007475-8ebe6f55a90a`
Grouped report: `Docs/researches/groups/group-007475-8ebe6f55a90a_research.md`

## `sources/perfetto/protos/perfetto/trace/chrome/BUILD.gn`
Purpose: Chrome trace proto build definition. Important config: base Chrome proto set and `minimal_complete_@TYPE@` lite-only target for `chrome_trace_packet.proto` with explicit deps on minimal/common/config/interned/profiling/track_event protos. Dependencies: trace-level minimal/common/config subpackages. Integration role: keeps Chrome’s binary footprint smaller by isolating the minimal packet view. Risks/study: `minimal_complete_@TYPE@` is intentionally lite-only; adding deps here directly impacts Chrome linkage size.
