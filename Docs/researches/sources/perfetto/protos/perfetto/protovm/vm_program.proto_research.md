# Research: sources/perfetto/protos/perfetto/protovm/vm_program.proto

Source group: `group-007475-8ebe6f55a90a`
Grouped report: `Docs/researches/groups/group-007475-8ebe6f55a90a_research.md`

## `sources/perfetto/protos/perfetto/protovm/vm_program.proto`
Purpose: schema for a small ProtoVM patch/merge program. Key symbols: `VmProgram`, `VmInstruction` with `oneof operation`, `AbortLevel`, `VmOpSelect` path traversal, register load, merge/set/delete ops, and `VmCursorEnum` for SRC/DST/BOTH cursors. Dependencies: self-contained. Integration role: defines binary-compatible instruction encoding for patch-style updates used by trace patch formats. Risks/study: proto2 optional fields mean many defaults are implicit; `VmOpSelect.PathComponent` semantics (`is_repeated`, map lookup via register, nested instructions) are the densest part to study because execution behavior depends on cursor and nesting rules.
