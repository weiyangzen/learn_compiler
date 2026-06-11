# Research: sources/perfetto/src/base/string_splitter.cc

Source group: `group-007484-1a5c652074d4`
Grouped report: `Docs/researches/groups/group-007484-1a5c652074d4_research.md`

## `sources/perfetto/src/base/string_splitter.cc`
- Purpose: destructive token iterator over mutable strings/buffers with optional empty-token retention and nested-splitting support.
- Important symbols: constructors from `std::string`, raw buffer, or outer splitter; `Initialize`; `Next`.
- Dependencies: `logging.h` for debug checks, mutable char access.
- Integration role: utility for low-allocation tokenization by replacing delimiters with `'\0'`.
- Risks: mutates input storage in place and assumes caller-provided buffers are writable; constructor from `std::string` forces terminal NUL by writing `next_[size-1] = '\0'` after sizing rules described in comments.
- Study notes: nested constructor scopes splitting to current token range only; `DISALLOW_EMPTY_TOKENS` skips repeated delimiters, `ALLOW_EMPTY_TOKENS` preserves them.
