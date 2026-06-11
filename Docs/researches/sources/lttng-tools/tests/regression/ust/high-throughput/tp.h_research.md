# Research: sources/lttng-tools/tests/regression/ust/high-throughput/tp.h

Source group: `group-007346-9e8d3898a269`
Grouped report: `Docs/researches/groups/group-007346-9e8d3898a269_research.md`

## `sources/lttng-tools/tests/regression/ust/high-throughput/tp.h`
- Purpose: declares the rich `tp:tptest` event schema used in throughput and format tests.
- Important symbols: event fields cover integers, network-order integers, arrays, text arrays, binary/text sequences, string, float, and double payloads.
- Dependencies/integration: reused conceptually by other tests that validate UST event content and formatting.
- Risks/study notes: because it exercises many field encodings, it is a useful schema for cross-format and decoding regressions, not just throughput.
