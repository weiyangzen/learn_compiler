# Research: sources/perfetto/include/perfetto/ext/base/string_view_splitter.h

Source group: `group-007462-9cd85271ead4`
Grouped report: `Docs/researches/groups/group-007462-9cd85271ead4_research.md`

## `sources/perfetto/include/perfetto/ext/base/string_view_splitter.h`
Purpose: non-destructive tokenizer over `StringView`. Important symbols: `StringViewSplitter`, `EmptyTokenMode`, `Next`, `NextToken`, `cur_token`, and `remainder`. Integration role: complements `StringSplitter` when input must remain immutable. Risk/study: returned views borrow the original buffer, and delimiter `'\0'` is specially supported.
