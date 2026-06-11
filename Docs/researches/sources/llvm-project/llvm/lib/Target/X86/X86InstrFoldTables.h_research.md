# Research: sources/llvm-project/llvm/lib/Target/X86/X86InstrFoldTables.h

Source group: `group-006622-2de9527bb29f`
Grouped report: `Docs/researches/groups/group-006622-2de9527bb29f_research.md`

## `sources/llvm-project/llvm/lib/Target/X86/X86InstrFoldTables.h`
- Purpose: declares the fold-table entry type and the public query helpers for folding/unfolding/broadcast lookups.
- Important symbols/config: `X86FoldTableEntry` contains `KeyOp`, `DstOp`, and `Flags`, with comparison helpers that make it sortable and searchable by opcode.
- Dependencies: includes `<cstdint>` and `llvm/Support/X86FoldTablesUtils.h` for flag definitions used by the implementation.
- Integration role: this header is the narrow interface used by other x86 backend code to ask “can this opcode fold/unfold/broadcast-fold?”
- Risks: the API exposes raw `Flags`; callers must interpret them consistently. The struct comment notes it is shared by fold and unfold tables, so key/destination meaning depends on context.
- Study notes: read with the `.cpp`; by itself the API is simple, but the meaning of each lookup is clarified only by the construction code there.
