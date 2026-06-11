# Research: sources/perfetto/include/perfetto/ext/base/regex.h

Source group: `group-007462-9cd85271ead4`
Grouped report: `Docs/researches/groups/group-007462-9cd85271ead4_research.md`

## `sources/perfetto/include/perfetto/ext/base/regex.h`
Purpose: move-only regex abstraction with hidden implementation and a copyable wrapper. Important symbols: `Regex`, `Regex::Create`, `CreateOrCheck`, full/partial match APIs with optional capture groups, `PartialMatchIterator`, `CaseSensitivity`, and `CopyableRegex`. Dependencies/integration: uses `StatusOr`, `std::string_view`, and a pimpl `RegexImpl` implemented elsewhere. Risks/study: match group views borrow from input text, copyability is intentionally expensive because copies recompile the pattern, and `CreateOrCheck` is for trusted constant patterns only.
