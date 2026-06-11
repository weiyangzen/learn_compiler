# Research: sources/perfetto/src/trace_processor/importers/systrace/systrace_parser.cc

Source group: `group-007518-0005e3ff07e6`
Grouped report: `Docs/researches/groups/group-007518-0005e3ff07e6_research.md`

## `sources/perfetto/src/trace_processor/importers/systrace/systrace_parser.cc`
Purpose: converts parsed systrace tracepoints into Perfetto storage objects: slices, async slices, instants, counters, and a few Android-specialized tracks.

Important symbols/configuration: `ParsePrintEvent`, `ParseZeroEvent`, `ParseKernelTracingMarkWrite`, and the central `ParseSystracePoint`; cached string IDs `lmk_id_`, `cookie_id_`, `utid_id_`, `end_utid_id_`; special handling for phases `B/E/S/F/I/N/G/H/C`.

Dependencies/integration: writes through `ProcessTracker`, `TrackTracker`, `TrackCompressor`, `SliceTracker`, `EventTracker`, `StatsTracker`, and `TraceStorage`; depends on `systrace_utils::ParseSystraceTracePoint` from the header.

Risks: semantics for `tgid==0` and counter events are intentionally non-uniform; async `S/F` uses legacy unnestable behavior for Android compatibility; LMK, `ScreenState`, and `battery_stats.*` are promoted to dedicated tracks, so downstream SQL likely depends on these names and track blueprints.

Study notes: this is the policy layer after string parsing; comments explain historical Android quirks and are important to preserve if changing counter/process attribution.
