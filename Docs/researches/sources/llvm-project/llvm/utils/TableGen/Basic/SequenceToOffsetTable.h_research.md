# Research: sources/llvm-project/llvm/utils/TableGen/Basic/SequenceToOffsetTable.h

Source group: `group-007274-58ff72d48b92`
Grouped report: `Docs/researches/groups/group-007274-58ff72d48b92_research.md`

## `sources/llvm-project/llvm/utils/TableGen/Basic/SequenceToOffsetTable.h`
- Purpose: generic compression utility for emitting many terminated sequences into one array while reusing suffix storage.
- Important symbols: template `SequenceToOffsetTable<SeqT, Less>`, `add`, `layout`, `get`, `emitStringLiteralDef`, `emit`; ordering is managed by `SeqLess`, suffix detection by `isSuffix`.
- Dependencies/integration/risk/study notes: used visibly by asm-writer, intrinsic, and target-library-info emitters; layout must happen exactly once after all `add` calls, and `get` requires the queried sequence to have been added or be a suffix of one that was; risk is subtle misuse of the add/layout lifecycle or assumptions about terminator/default element behavior.
