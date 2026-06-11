# Research: sources/perfetto/src/protozero/text_to_proto/text_to_proto.cc

Source group: `group-007495-bbe045e4c488`
Grouped report: `Docs/researches/groups/group-007495-bbe045e4c488_research.md`

## `sources/perfetto/src/protozero/text_to_proto/text_to_proto.cc`
Purpose: parses a restricted textproto-like syntax into binary protobuf using a `FileDescriptorSet` and raw protozero message emission.

- Important symbols: lexer/parser state enum `ParseState`, `Token`, `ParserDelegateContext`, `ErrorReporter`, `ParserDelegate`, top-level `Parse`, `AddNestedDescriptors`, and exported `TextToProto`.
- Dependencies: protozero `Message`/`HeapBuffered`, descriptor protos from `descriptor.gen.h`, Perfetto status and string utilities, STL containers, C stdlib/stdio.
- Integration role: descriptor-driven bridge from textual config/input to serialized proto bytes; walks descriptors/maps by fully qualified type name, emits fields via low-level `Append*` APIs.
- Risks: numeric parsing is limited. `ParseInteger` uses `sscanf(..., "%" PRIu64)` into unsigned storage, so negative numeric literals accepted lexically may not be robustly handled for integer fields. String escaping supports C-style escapes and strict 3-digit octal only; invalid input becomes formatted errors. Field lookup is linear per message. Duplicate non-repeated fields are rejected.
- Study notes: grammar is intentionally simple: comments start with `#`, strings are double-quoted only, nesting uses `{}` with optional `:` before values, and only bool/enum identifiers are supported as bare words. `FieldToTypeName` and error formatting make the parser user-facing.
