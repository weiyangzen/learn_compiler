# Research: sources/perfetto/src/trace_processor/importers/proto/string_encoding_utils.h

Source group: `group-007516-078a7a293bcb`
Grouped report: `Docs/researches/groups/group-007516-078a7a293bcb_research.md`

## `sources/perfetto/src/trace_processor/importers/proto/string_encoding_utils.h`
Declares three conversion helpers and documents their contract: Latin-1 never fails, UTF-16 invalid units become replacement characters, and callers must handle BOM/endianness decisions themselves. This is a utility-only boundary with no trace-context dependency. Study note: the comments make it explicit these routines are normalization helpers, not validators.
