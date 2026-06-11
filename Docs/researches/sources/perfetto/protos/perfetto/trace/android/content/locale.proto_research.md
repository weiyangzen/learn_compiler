# Research: sources/perfetto/protos/perfetto/trace/android/content/locale.proto

Source group: `group-007475-8ebe6f55a90a`
Grouped report: `Docs/researches/groups/group-007475-8ebe6f55a90a_research.md`

## `sources/perfetto/protos/perfetto/trace/android/content/locale.proto`
Purpose: legacy locale representation. Key symbols: deprecated `LocaleProto` with language/country/variant/script. Dependencies: self-contained. Integration role: older field type retained for compatibility with deprecated configuration fields. Risks/study: whole message is deprecated, so new consumers should prefer newer string list forms where available.
