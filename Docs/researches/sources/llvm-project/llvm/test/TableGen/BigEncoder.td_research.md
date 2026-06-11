# Research: sources/llvm-project/llvm/test/TableGen/BigEncoder.td

Source group: `group-006989-4ad8a5d7d638`
Grouped report: `Docs/researches/groups/group-006989-4ad8a5d7d638_research.md`

## `sources/llvm-project/llvm/test/TableGen/BigEncoder.td`
Purpose: regression for emitter generation when instruction encodings exceed 64 bits (`bits<65> Inst`). Key instructions `foo`, `bar`, and `biz` map sliced immediate fields into various bit positions; `CHECK`s verify `insertBits`/`extractBitsAsZExtValue` logic. Role: exercises encoder codegen for large APInt-backed instruction values. Risk/study note: offset handling and multipart field extraction are the main failure points.
