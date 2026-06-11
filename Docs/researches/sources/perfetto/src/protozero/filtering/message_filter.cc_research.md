# Research: sources/perfetto/src/protozero/filtering/message_filter.cc

Source group: `group-007493-653779d4aadb`
Grouped report: `Docs/researches/groups/group-007493-653779d4aadb_research.md`

## `sources/perfetto/src/protozero/filtering/message_filter.cc`
- Purpose: streaming protobuf rewriter that drops disallowed fields, recurses into allowed submessages, and optionally rewrites allowed string payloads in place.
- Important symbols/functions: inline append helpers `AppendVarInt`, `AppendFixed`, `AppendLenDelim`; `MessageFilter::Config::{LoadFilterBytecode,SetFilterRoot}`; `FilterMessageFragments`; hot-path `FilterOneByte`; `SetUnrecoverableErrorState`; `IncrementCurrentFieldUsage`.
- Core algorithm: allocate output buffer bounded by input size; tokenize input byte-by-byte with `MessageTokenizer`; query filter by `(msg_index, field_id)`; copy simple allowed fields, recurse on allowed nested len-delimited fields, skip denied fields, and route allowed filter-string fields through `StringFilter` after payload capture.
- Integration role: runtime enforcement engine using `FilterBytecodeParser` state plus `StringFilter` rules. Supports fragmentary input slices and root rebasing for service-side filtering.
- Dependencies: parser, tokenizer, proto utils for tag/varint writing and redundant length backfill, Perfetto logging/compiler macros, `StringFilter`.
- Risks: malformed nested lengths trigger unrecoverable reset-to-drop mode; output is semantically equivalent but not bitwise identical because redundant varints are normalized except reserved length fields; state machine relies on stack accounting and tokenizer quiescence at submessage boundaries.
- Study notes: len-delimited fields are ambiguous between strings/bytes and submessages, so correctness depends entirely on bytecode metadata. `passthrough` behavior is realized by allowing whole submessages and therefore preserving unknown fields inside them.
