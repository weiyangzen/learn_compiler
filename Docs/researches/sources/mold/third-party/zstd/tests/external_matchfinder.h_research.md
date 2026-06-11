# Research: sources/mold/third-party/zstd/tests/external_matchfinder.h

Source group: `group-007450-0e6ae7bd1d53`
Grouped report: `Docs/researches/groups/group-007450-0e6ae7bd1d53_research.md`

## `sources/mold/third-party/zstd/tests/external_matchfinder.h`
- Purpose: header exposing the external matchfinder test enum and callback prototype.
- Key symbols/config: `EMF_testCase` enumerates success, malformed-sequence, and error-return modes; `zstreamSequenceProducer()` matches zstd’s external sequence producer signature.
- Dependencies/integration: defines `ZSTD_STATIC_LINKING_ONLY` before including `zstd.h`, so it expects static-linking-only declarations to be available.
- Risks/study notes: enum values are part of test-case selection state shared with `external_matchfinder.c`; consumers should treat it as test-only surface.
