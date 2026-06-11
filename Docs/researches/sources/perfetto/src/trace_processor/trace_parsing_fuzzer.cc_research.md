# Research: sources/perfetto/src/trace_processor/trace_parsing_fuzzer.cc

Source group: `group-007537-e6adf2c8c22a`
Grouped report: `Docs/researches/groups/group-007537-e6adf2c8c22a_research.md`

## `sources/perfetto/src/trace_processor/trace_parsing_fuzzer.cc`
Purpose: libFuzzer entrypoint for trace parsing robustness. Important symbols: `FuzzTraceProcessor` creates a `TraceProcessorStorage`, copies arbitrary input into owned memory, calls `Parse`, and if that succeeds calls `NotifyEndOfFile`; `LLVMFuzzerTestOneInput` forwards to it. Dependencies: `TraceProcessorStorage` and basic logging/status support. Integration role: stress-tests parser/tokenizer/importer paths against random bytes. Risks/study notes: harness intentionally ignores non-OK statuses, so it focuses on crash resistance rather than semantic correctness; copying fuzz input into a new buffer matches the ownership expectations of `Parse`.
