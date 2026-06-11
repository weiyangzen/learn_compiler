# Research: sources/perfetto/src/protozero/filtering/message_tokenizer.h

Source group: `group-007493-653779d4aadb`
Grouped report: `Docs/researches/groups/group-007493-653779d4aadb_research.md`

## `sources/perfetto/src/protozero/filtering/message_tokenizer.h`
- Purpose: inline schema-less protobuf tokenizer that converts a byte stream into field tokens without allocating or needing descriptors.
- Important symbols: `MessageTokenizer::Token`, `Push(uint8_t)`, `idle()`, `state()`, internal FSM states `kFieldPreamble`, `kVarIntValue`, `kFixedIntValue`, `kLenDelimited`, and unrecoverable error states.
- Core behavior: accumulates varints for field tags, varint payloads, and lengths; accumulates fixed32/fixed64 payload bytes directly; returns a token only when a full field header/value boundary is known.
- Integration role: hot-path primitive used by `MessageFilter` to process fragmented input byte-by-byte.
- Dependencies: Perfetto compiler/logging macros and proto wire-type utilities.
- Risks: cannot distinguish bytes/string from submessage for len-delimited fields, so caller must know from schema/bytecode; invalid wire types, huge lengths, and oversized varints push the FSM into unrecoverable states.
- Study notes: `Push` is intentionally inline for performance; comments mention measurable end-to-end gains from keeping this logic visible to the compiler.
