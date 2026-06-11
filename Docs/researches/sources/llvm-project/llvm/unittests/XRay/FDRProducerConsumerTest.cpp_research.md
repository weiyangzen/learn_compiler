# Research: sources/llvm-project/llvm/unittests/XRay/FDRProducerConsumerTest.cpp

Source group: `group-007271-5f24d0aaefa7`
Grouped report: `Docs/researches/groups/group-007271-5f24d0aaefa7_research.md`

## `sources/llvm-project/llvm/unittests/XRay/FDRProducerConsumerTest.cpp`
- Purpose: typed round-trip tests for FDR record serialization/deserialization across writer, file-header reader, producer, and consumer layers.
- Coverage/integration: template specializations construct each record kind, `FDRTraceWriter` emits a buffer with `BufferExtents`, `FileBasedRecordProducer` rehydrates records, `LogBuilderConsumer` stores them, and a second writer must reproduce identical payload bytes; separate typed suites cover pre-v5 and v5-only record sets.
- Risks/study notes: this is wire-format compatibility coverage, so failures here likely indicate ABI/encoding drift rather than logic bugs in higher-level analysis.
