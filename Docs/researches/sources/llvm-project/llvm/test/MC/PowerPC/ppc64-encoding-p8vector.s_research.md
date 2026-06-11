# Research: sources/llvm-project/llvm/test/MC/PowerPC/ppc64-encoding-p8vector.s

Source group: `group-006932-5ac362b61d6b`
Grouped report: `Docs/researches/groups/group-006932-5ac362b61d6b_research.md`

## `sources/llvm-project/llvm/test/MC/PowerPC/ppc64-encoding-p8vector.s`
- Purpose: focused encoding test for a small Power8 vector subset.
- Important symbols/config: tests `vpksdss`, `vpksdus`, `vpkudus`, `vpkudum`, `vupkhsw`, and `vupklsw` under BE/LE triples.
- Coverage centers on pack/unpack opcodes for signed/unsigned doubleword-to-word style vector operations.
- Dependencies/integration: validates that the PowerPC MC layer exposes these ISA encodings and byte ordering correctly for both endiannesses.
- Risks: narrow scope; it only guards a handful of opcodes, so related vector instructions must be covered elsewhere.
- Study notes: the instruction families come in closely related opcode pairs, making this file a compact pattern reference for Power8 vector packing encodings.
