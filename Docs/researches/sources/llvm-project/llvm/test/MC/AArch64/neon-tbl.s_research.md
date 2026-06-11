# Research: sources/llvm-project/llvm/test/MC/AArch64/neon-tbl.s

Source group: `group-006753-1611c6cd49de`
Grouped report: `Docs/researches/groups/group-006753-1611c6cd49de_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/neon-tbl.s`
Purpose: validates table lookup instructions `tbl` and `tbx` for table lists of one to four consecutive vector registers, in both `8b` and `16b` destination widths. Important symbols are brace-enclosed register lists, including wraparound sequences like `{ v31.16b, v0.16b, ... }`; config is `arm64 +neon`. Integration role is parser/encoder coverage for one of the more specialized cross-register shuffle operations; risk is no negative checks for non-consecutive table lists or bad counts. Study note: the table-count field is easy to see in the second opcode byte as the list grows from one to four registers.
