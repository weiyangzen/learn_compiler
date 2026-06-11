# Research: sources/mold/third-party/zstd/tests/fuzz/fuzz_data_producer.c

Source group: `group-007450-0e6ae7bd1d53`
Grouped report: `Docs/researches/groups/group-007450-0e6ae7bd1d53_research.md`

## `sources/mold/third-party/zstd/tests/fuzz/fuzz_data_producer.c`
- Purpose: deterministic byte-consumption utility for turning fuzzer input into bounded integers and for splitting the input into control bytes vs payload bytes.
- Key symbols/config: opaque `FUZZ_dataProducer_t`, `FUZZ_dataProducer_uint32Range()`, `FUZZ_dataProducer_int32Range()`, `remainingBytes()`, `rollBack()`, `contract()`, `reserveDataPrefix()`.
- Dependencies/integration: used pervasively across fuzz targets to derive parameters while preserving some tail bytes as the actual tested payload.
- Risks/study notes: values are read from the end of the buffer, not the front; once the producer is empty, range APIs collapse to the minimum value, which biases late-stage choices toward defaults.
