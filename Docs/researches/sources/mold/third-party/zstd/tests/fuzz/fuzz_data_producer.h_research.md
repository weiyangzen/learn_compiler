# Research: sources/mold/third-party/zstd/tests/fuzz/fuzz_data_producer.h

Source group: `group-007450-0e6ae7bd1d53`
Grouped report: `Docs/researches/groups/group-007450-0e6ae7bd1d53_research.md`

## `sources/mold/third-party/zstd/tests/fuzz/fuzz_data_producer.h`
- Purpose: public header for the fuzz data producer abstraction.
- Key symbols/config: declares lifecycle, integer-generation, rollback, contraction, and prefix-reservation APIs; comments document the “read from the end” model.
- Dependencies/integration: included by fuzz helpers and essentially every target.
- Risks/study notes: the semantics of `contract()` and `reserveDataPrefix()` are easy to misread; they discard a prefix and keep only the last `N` bytes as active producer state.
