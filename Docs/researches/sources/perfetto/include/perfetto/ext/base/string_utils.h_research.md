# Research: sources/perfetto/include/perfetto/ext/base/string_utils.h

Source group: `group-007462-9cd85271ead4`
Grouped report: `Docs/researches/groups/group-007462-9cd85271ead4_research.md`

## `sources/perfetto/include/perfetto/ext/base/string_utils.h`
Purpose: broad string utility surface covering case conversion, parsing, formatting, trimming, hex encoding, splitting, and stack strings. Important symbols: `CStringTo*` and `StringViewTo*` parsers, `StartsWith`/`EndsWith`/`Contains`, `TrimWhitespace`, `ToHex`, `ReplaceAll`, `SprintfTrunc`, `FindLineWithOffset`, and `StackString<N>`. Dependencies/integration: mixes C and C++ parsing APIs and leans on `StringView`. Risks/study: conversion helpers intentionally mimic some `strtol` quirks, `SprintfTrunc` changes standard snprintf semantics, and `CheckAsciiAndRemoveInvalidUTF8` has validation side effects.
