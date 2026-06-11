# Research: sources/perfetto/src/protozero/filtering/string_filter_unittest.cc

Source group: `group-007494-6f03161c77ac`
Grouped report: `Docs/researches/groups/group-007494-6f03161c77ac_research.md`

## `sources/perfetto/src/protozero/filtering/string_filter_unittest.cc`
Purpose: behavior spec for `StringFilter`, especially regex-driven redaction and atrace-specific policies. Important coverage: `kMatchRedactGroups`, `kAtraceMatchRedactGroups`, `kMatchBreak`, `kAtraceMatchBreak`, `kAtraceRepeatedSearchRedactGroups`, semantic-type masks via `SemanticTypeMask::FromWords`, and rule replacement by name. Integration/risk notes: tests show in-place mutation through `MaybeFilter(char*, size_t, semantic_type)`, validate non-UTF / serialized protobuf payloads are left untouched, and expose semantic-type edge cases up to 127 plus a “safe default” for `>=128`; comments around default semantic mask behavior are internally inconsistent, so actual implementation should be cross-checked before relying on test comments alone.
