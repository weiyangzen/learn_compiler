# Research: sources/perfetto/src/protozero/filtering/string_filter.cc

Source group: `group-007493-653779d4aadb`
Grouped report: `Docs/researches/groups/group-007493-653779d4aadb_research.md`

## `sources/perfetto/src/protozero/filtering/string_filter.cc`
- Purpose: implements regex-based redaction/drop policies for allowed string fields, with optional atrace-specific gating and semantic-type matching.
- Important symbols/functions: `FindAtracePayloadPtr`, `StartsWith`, `RedactMatches`, `StringFilter::AddRule`, `MaybeFilterInternal`; constants `kRedacted = "P60REDACTED"` and fill char `'-'`.
- Core behavior: rules are evaluated in insertion order; some policies reject entire strings (`kMatchBreak`, `kAtraceMatchBreak`), others redact matched capture groups in place, and `kAtraceRepeatedSearchRedactGroups` can redact multiple partial matches.
- Integration role: invoked by `MessageFilter` after a filter bytecode marks a string field as `filter_string_field()`, optionally carrying semantic type from bytecode/query results.
- Dependencies: regex wrapper `perfetto::base::CopyableRegex`, compiler macros, standard string utilities.
- Risks: in-place redaction mutates the output buffer directly; rule ordering matters because first matching redact/break exits; atrace fast paths depend on string shape heuristics and may skip work for common non-matching cases.
- Study notes: named-rule replacement is implemented in `AddRule`, which matters when v54 config overlays override base string filter chains.
