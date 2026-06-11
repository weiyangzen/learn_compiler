# Research: sources/perfetto/src/trace_redaction/verify_integrity.cc

Source group: `group-007544-0ec21bbf7208`
Grouped report: `Docs/researches/groups/group-007544-0ec21bbf7208_research.md`

## `sources/perfetto/src/trace_redaction/verify_integrity.cc`
- Purpose: preflight collector that rejects malformed or privacy-risky traces before other collectors/builders/transforms operate.
- Checks performed: every packet must have `trusted_uid <= Context::kMaxTrustedUid`; ftrace bundles must not report lost events, errors, missing CPU, or legacy `ftrace_clock`; every ftrace event must have timestamp and pid; packets carrying `process_tree` or `process_stats` must have packet timestamps; `trace_stats` and each `buffer_stats` are rejected on failed flushes, patch failures, ABI violations, or writer packet loss.
- Dependencies/integration: runs as a `CollectPrimitive` but deliberately does not populate `Context`; added first in `TraceRedactor::CreateInstance` when `Config.verify` is enabled.
- Risks/study notes: the lost-events check redundantly tests `events.has_lost_events() && events.has_lost_events()` rather than inspecting the boolean value; behavior is intentionally strict and will reject traces that other tools might partially salvage.
