# Research: sources/perfetto/src/trace_processor/importers/ftrace/ftrace_parser.cc

Source group: `group-007508-1ddf596208ba`
Grouped report: `Docs/researches/groups/group-007508-1ddf596208ba_research.md`

## `sources/perfetto/src/trace_processor/importers/ftrace/ftrace_parser.cc`
Purpose: main ftrace ingestion/normalization implementation for trace processor. It decodes `FtraceStats`, generic and typed `FtraceEvent` payloads, writes raw rows into `ftrace_event_table`, and fans out selected events into higher-level trackers for slices, counters, thread/process metadata, scheduler state, device power, network, filesystem, memory, GPU, binder, Trusty, and vendor-specific subsystems.

Important symbols/configuration:
- File-local helpers like `GetUfsCmdString`, `GetDpmCallbackEventString`, `ConstructCallbackPhaseName`, `GetMmEventTypeStr`, and `InsertFieldIntoArgs` centralize string/arg conversion.
- `kKernelFunctionFields` marks proto fields whose integer IDs should be resolved through interned kernel symbol tables when filling raw args.
- `FtraceParser::ParseFtraceStats` records begin/end stats, computes deltas, persists setup errors in stats/metadata, and hard-fails on critical ftrace parse ABI errors unless `ignore-ftrace-parse-errors=true` is set in dev flags.
- `MaybeOnFirstFtraceEvent` computes hard-drop and soft-drop timestamps from trace config + metadata; this gates whether events populate only raw storage or also higher-level models.
- `ParseFtraceEvent` is the central dispatcher: decode top-level fields, optionally write raw (`ParseTypedFtraceToRaw` / generic raw), then invoke dedicated parsers by `FtraceEvent::*FieldNumber`.
- The constructor interns a very large set of string IDs, precomputes descriptor field-name lookup tables, and prepares mm/f2fs naming tables to keep hot paths allocation-light.

Dependencies:
- Heavy dependence on `TraceProcessorContext` services: `storage`, `stats_tracker`, `metadata_tracker`, `process_tracker`, `cpu_tracker`, `event_tracker`, `slice_tracker`, `track_tracker`, `track_compressor`, `gpu_tracker`, `thread_state_tracker`.
- Uses many specialized importer trackers (`BinderTracker`, `GenericFtraceTracker`, `PkvmHypervisorCpuTracker`, `FtraceSchedEventTracker`, `SyscallTracker`, `SystraceParser`, `DrmTracker`, `ThermalTracker`, `V4l2Tracker`, etc.).
- Relies on generated pbzero decoders and `ftrace_descriptors` metadata for schema-aware raw ingestion.
- Uses `PacketSequenceStateGeneration` interned data for kernel symbol resolution.

Integration role:
- This is the bridge between low-level ftrace protobuf packets and Perfetto’s typed storage model.
- It supports two parallel outputs:
  - faithful/raw event preservation in `ftrace_event_table` + args
  - semantic higher-level tracks/counters/slices used by UI and metrics
- It also contains compatibility logic for kernel-version-specific event sequences (`CMA`, task state decoding), malformed traces, and vendor driver quirks (`DPU`, suspend/resume, GPU/Trusty/vendor counters).

Risks:
- `ParseFtraceEvent` is a giant switch and hot path; maintainability and regression risk are high when adding new event types.
- `kKernelFunctionFields` lookup is linear on every raw typed event field and is called out as a hot-path TODO.
- Correctness depends on external ordering assumptions: begin/end pairing, per-CPU buffer validity, device PM cookieing by synthesized names, and matching start/end by inode+offset or tag/device IDs.
- Several paths silently skip bad/missing context (`no pid`, missing interned symbols, stale gpu pid, unmatched fs read end, invalid TCP state), which is pragmatic but can hide data loss.
- State machines/maps (`active_wakelock_to_count_`, `active_rpm_tracks_`, suspend bug workaround, CMA migration cache, socket stream mapping) can accumulate subtle mismatch bugs if trace ordering changes.

Study notes:
- Read `ParseFtraceStats`, `MaybeOnFirstFtraceEvent`, `ParseFtraceEvent`, `ParseTypedFtraceToRaw`, and `InternedKernelSymbolOrFallback` first; they define the parser’s contract.
- Then scan the event handlers by subsystem: scheduler/systrace, memory reclaim/CMA/ION, IO/network, suspend/power, Trusty/vendor events.
- Pay attention to the distinction between:
  - `event_tracker->PushCounter`
  - `slice_tracker->Begin/End/Scoped`
  - raw-table insertion via `ArgsTracker`
- The file shows Perfetto’s pattern for progressively lifting raw kernel events into richer semantic models while still preserving original data.
