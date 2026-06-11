# Research: sources/perfetto/include/perfetto/ext/base/string_splitter.h

Source group: `group-007462-9cd85271ead4`
Grouped report: `Docs/researches/groups/group-007462-9cd85271ead4_research.md`

## `sources/perfetto/include/perfetto/ext/base/string_splitter.h`
Purpose: destructive zero-copy tokenizer for mutable strings/C buffers. Important symbols: `StringSplitter`, `EmptyTokenMode`, `Next`, `NextToken`, `cur_token`, `remainder`, and constructors for owned string, raw buffer, or nested splitting. Integration role: offers `strtok`-like behavior without heap allocation. Risks/study: it mutates input by inserting terminators, so token lifetimes and buffer ownership are critical.
