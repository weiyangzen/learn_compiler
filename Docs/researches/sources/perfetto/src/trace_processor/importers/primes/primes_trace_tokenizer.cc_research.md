# Research: sources/perfetto/src/trace_processor/importers/primes/primes_trace_tokenizer.cc

Source group: `group-007512-424ffba4f10e`
Grouped report: `Docs/researches/groups/group-007512-424ffba4f10e_research.md`

## `sources/perfetto/src/trace_processor/importers/primes/primes_trace_tokenizer.cc`
- Purpose: buffers an entire Primes trace proto, extracts trace start time, computes absolute edge timestamps from offsets, and pushes per-edge blobs into sorter.
- Key symbols: `ToNanos`, `trace_file_clock_`, `OnPushDataToSorter` whole-buffer decode of `primespb::Trace`, per-edge `TraceBlobView` slicing, clock conversion via `ClockTracker`.
- Dependencies/integration: depends on `TraceBlobViewReader`, primes pbzero decoders, sorter stream, and import logs for malformed timestamps.
- Risks/study notes: requires `start_time`; missing `trace_start_offset` only logs and skips edge; tokenizer does not clear reader after push in visible code, so idempotency/lifecycle relies on surrounding reader semantics.
