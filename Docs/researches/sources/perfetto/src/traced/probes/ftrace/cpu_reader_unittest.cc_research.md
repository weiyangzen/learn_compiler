# Research: sources/perfetto/src/traced/probes/ftrace/cpu_reader_unittest.cc

Source group: `group-007548-4cf3b734029e`
Grouped report: `Docs/researches/groups/group-007548-4cf3b734029e_research.md`

## `sources/perfetto/src/traced/probes/ftrace/cpu_reader_unittest.cc`
Purpose: exhaustive unit/regression coverage for `CpuReader`, the ftrace ring-buffer page parser and event-to-proto encoder. The file validates low-level binary decoding, page-header parsing, page payload walking, event filtering, packet splitting, metadata extraction, compact sched encoding, generic-event fallback, kprobe handling, frozen-buffer reads, and clock snapshot propagation.

Important symbols/configuration:
- `ConfigForTesting` / `EmptyConfig`: construct `FtraceDataSourceConfig` with controlled filters, compact-sched mode, print filtering, kprobe map, syscall-FD tracking, and optional generic descriptor emission.
- `WithinOneMicrosecond`: timestamp matcher used throughout for ABI-level timestamp checks.
- `MockTracefs`: mock `Tracefs` surface for translation-table and CPU-count interactions.
- `ProtoProvider`, `BundleProvider`, `BinaryWriter`: local test harnesses for generating raw binary event payloads and decoding resulting protobuf bundles.
- `CpuReaderParsePagePayloadTest`: fixture owning `TraceWriterForTesting`, `FtraceMetadata`, `CompactSchedBuffer`, descriptor cache, and `CpuReader::Bundler`.
- Large `ExamplePage` fixtures model real/synthetic ftrace pages, including malformed pages and kernel-version-specific layouts.

Dependencies:
- Core parser/config classes: `cpu_reader.h`, `proto_translation_table.h`, `ftrace_config_muxer.h`, `compact_sched.h`, `event_info.h`, `tracefs.h`.
- Test support and output plumbing: `cpu_reader_support.h`, `TraceWriterForTesting`, gtest/gmock.
- Generated proto APIs for concrete ftrace events, compact sched, generic events, stats, and test-only fake protos.

Integration role:
- Serves as the main behavioral spec for `CpuReader`’s ABI contract with kernel ftrace pages and Perfetto trace packets.
- Confirms integration between translation tables and runtime config filtering.
- Verifies that metadata side channels (`pids`, renamed tasks, fds, inode/device pairs) are populated while parsing.
- Exercises both compile-time proto-backed events and runtime-created generic/self-describing events.

Risks:
- Heavy reliance on hand-authored hex fixtures makes maintenance expensive; parser changes can require broad fixture updates.
- Many assertions encode kernel ABI quirks and historical bugs; refactors can silently regress compatibility if these tests are weakened.
- Some behavior is platform-conditional (`PERFETTO_OS_APPLE`), so parity across hosts is intentionally uneven.
- A few helpers are subtly low-level (`BinaryWriter::WriteFixedString`, absolute timestamp fixture decoding), so misreading endianness/layout would cause misleading failures.

Study notes:
- Good entry points are `ParseSinglePrint`, `ParseSixSchedSwitch`, `ParseAbsoluteTimestamp`, `ProcessPagesForDataSourceError`, and the generic-event tests; together they show the parser pipeline from page header to emitted bundle.
- Compact sched mode buffers sched fields into `CompactSchedBuffer` instead of emitting normal per-event payloads.
- Lost-events markers split bundles and update `previous_bundle_end_timestamp`; this is explicitly tested.
- Generic events support two encodings: legacy `GenericFtraceEvent` payloads and self-describing unknown proto fields plus serialized descriptors.
