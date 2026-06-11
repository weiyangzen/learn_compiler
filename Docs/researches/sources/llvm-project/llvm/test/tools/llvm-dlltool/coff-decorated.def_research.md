# Research: sources/llvm-project/llvm/test/tools/llvm-dlltool/coff-decorated.def

Source group: `group-006996-22991af24aea`
Grouped report: `Docs/researches/groups/group-006996-22991af24aea_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-dlltool/coff-decorated.def`
- Purpose/role: Tests `llvm-dlltool` parsing and naming of decorated i386 exports, aliases, stdcall/fastcall decoration, and export renaming.
- Key content: DEF file includes plain exports, `@`/`==` aliases, C++ mangled names, and exported-as/internal-name mismatches. Checks inspect both archive metadata and weak alias symbols via `llvm-nm`.
- Risks/study notes: Very useful for Windows calling-convention name rules. Sensitive to exact import symbol spelling (`__imp__`, `_`, `@`).
