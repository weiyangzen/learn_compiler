# Research: sources/mold/third-party/zstd/tests/external_matchfinder.c

Source group: `group-007450-0e6ae7bd1d53`
Grouped report: `Docs/researches/groups/group-007450-0e6ae7bd1d53_research.md`

## `sources/mold/third-party/zstd/tests/external_matchfinder.c`
- Purpose: test implementation for external sequence-producer scenarios, including both valid sequence generation and deliberately invalid/error cases.
- Key symbols/config: `simpleSequenceProducer()` builds matches from a tiny hash table; `zstreamSequenceProducer()` switches on `EMF_testCase` and emits zero sequences, one big literal sequence, many sequences, invalid offsets/lengths, or error sentinel returns.
- Dependencies/integration: depends on `external_matchfinder.h` and `zstd_compress_internal.h` for `ZSTD_Sequence`, hashing, counting, and match-length constants; intended for tests around zstd’s external sequence producer API.
- Risks/study notes: `outSeqsCapacity` is ignored in both the simple and synthetic cases, so correctness assumes the caller provisioned enough sequence slots; invalid cases intentionally violate API contracts to test validation.
