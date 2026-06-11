# Research: sources/perfetto/test/end_to_end_shared_memory_fuzzer.cc

Source group: `group-007561-9ccefcd7f6a4`
Grouped report: `Docs/researches/groups/group-007561-9ccefcd7f6a4_research.md`

## `sources/perfetto/test/end_to_end_shared_memory_fuzzer.cc`
Purpose: libFuzzer target that feeds arbitrary bytes through a fake producer into Perfetto shared-memory ingestion. Important symbols: inner `FakeProducer`, `FuzzerFakeProducerThread`, `FuzzTestHelper` overriding `ReadTraceData` to skip validation, and `LLVMFuzzerTestOneInput`. Dependencies: IPC producer client, trace writer, service startup, and raw proto append APIs. Integration role: robustness testing for shared-memory transport and parser paths under malformed payloads. Risk/study note: it intentionally avoids semantic verification because corruption is expected.
