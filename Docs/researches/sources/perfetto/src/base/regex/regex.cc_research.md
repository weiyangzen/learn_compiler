# Research: sources/perfetto/src/base/regex/regex.cc

Source group: `group-007484-1a5c652074d4`
Grouped report: `Docs/researches/groups/group-007484-1a5c652074d4_research.md`

## `sources/perfetto/src/base/regex/regex.cc`
- Purpose: backend-agnostic `Regex` wrapper with runtime API and compile-time backend selection.
- Important symbols: backend-selection macro chain, `RegexImpl`, `Regex::{Create, CreateOrCheck, GlobalReplace, FullMatch, PartialMatch, PartialMatchAll}`, `CopyableRegex`.
- Dependencies: build flags, optional runtime flag `PERFETTO_FLAGS_USE_PCRE2`, selected backend header, `StatusOr`, logging checks.
- Integration role: stable public regex API that hides backend choice and provides copyable wrapper by recompiling from stored pattern/case sensitivity.
- Risks: `PartialMatchIterator` advances by one byte on empty matches, which avoids infinite loops but can split UTF-8 code units if patterns operate on multibyte text; copy assignment explicitly destroys/reconstructs object.
- Study notes: preference order is forced-std, then PCRE2 when both compiled and runtime flag enabled, then RE2, else std::regex.
