# Research: sources/perfetto/src/tracing/service/packet_stream_validator_fuzzer.cc

Source group: `group-007555-7650cd3de5bc`
Grouped report: `Docs/researches/groups/group-007555-7650cd3de5bc_research.md`

## `sources/perfetto/src/tracing/service/packet_stream_validator_fuzzer.cc`
- Purpose: fuzz harness for validator robustness against arbitrary fragmented byte streams.
- Important symbols: `LLVMFuzzerTestOneInput` interprets each leading byte as the next slice length, builds `Slices`, and calls `Validate()`.
- Dependencies/integration: libFuzzer entrypoint, `Slice` non-owning views, validator utility.
- Risks/study notes: harness exercises cross-slice parser state aggressively because fragmentation pattern is data-driven.
