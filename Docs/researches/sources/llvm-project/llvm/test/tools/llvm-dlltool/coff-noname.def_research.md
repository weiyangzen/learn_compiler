# Research: sources/llvm-project/llvm/test/tools/llvm-dlltool/coff-noname.def

Source group: `group-006996-22991af24aea`
Grouped report: `Docs/researches/groups/group-006996-22991af24aea_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-dlltool/coff-noname.def`
- Purpose/role: Verifies `NONAME` ordinal-only exports and ordinary named exports on i386, including `--kill-at` spelling.
- Key content: `ByOrdinalFunction @ 1 NONAME` and `ByNameFunction`; checks require `Name type: ordinal` for the former and normal noprefix handling for the latter.
- Risks/study notes: Important distinction between import-library symbol naming and DLL export table naming when `NONAME` suppresses exported name storage.
