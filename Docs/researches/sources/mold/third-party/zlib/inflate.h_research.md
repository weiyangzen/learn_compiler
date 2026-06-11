# Research: sources/mold/third-party/zlib/inflate.h

Source group: `group-007431-7b2bcbae26f1`
Grouped report: `Docs/researches/groups/group-007431-7b2bcbae26f1_research.md`

## `sources/mold/third-party/zlib/inflate.h`
Purpose: internal definition of the inflate state machine and its persistent state. Important content is the `inflate_mode` enum documenting legal state transitions and `struct inflate_state`, which stores wrapper mode, checksums, sliding window, bit accumulator, dynamic Huffman workspace, and diagnostic fields like `sane`, `back`, and `was`. Integration role is the private ABI between `inflate.c`, `infback.c`, `inffast.c`, and tree-building code; risk is tight coupling, so any field-layout change must be coordinated across all internal consumers.
