# Research: sources/perfetto/src/protozero/filtering/filter_util.h

Source group: `group-007493-653779d4aadb`
Grouped report: `Docs/researches/groups/group-007493-653779d4aadb_research.md`

## `sources/perfetto/src/protozero/filtering/filter_util.h`
- Purpose: declares the host-only schema utility for loading descriptors, deduplicating message shapes, generating bytecode, printing text views, and resolving field paths.
- Important structures: `FilterUtil::Message`, nested `Message::Field`, descriptor graph `descriptors_`, `DescriptorsByNameMap`.
- Configuration surface: supports loading from source `.proto` files or precompiled `FileDescriptorSet`, selecting a root message, choosing minimum bytecode version in `GenerateFilterBytecode`, and redirecting text output stream for tests.
- Integration role: main authoring/inspection tool for filters used by tests and likely by external tooling (`proto_filter` mentioned in comments).
- Dependencies: protobuf descriptors, `FilterBytecodeGenerator`, standard containers; `std::list<Message>` is chosen for pointer stability.
- Risks: dedupe can alias structurally identical leaf messages, so downstream consumers must not assume unique schema identity per original type after `Dedupe()`.
- Study notes: `Field::is_simple()` is the main discriminator for generator coalescing; annotation-backed downgrade flags live on fields, not generator config.
