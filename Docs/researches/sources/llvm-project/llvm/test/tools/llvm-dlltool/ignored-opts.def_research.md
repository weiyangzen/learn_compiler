# Research: sources/llvm-project/llvm/test/tools/llvm-dlltool/ignored-opts.def

Source group: `group-006996-22991af24aea`
Grouped report: `Docs/researches/groups/group-006996-22991af24aea_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-dlltool/ignored-opts.def`
- Purpose/role: Confirms legacy temp-file options are accepted/ignored without breaking import library generation.
- Key content: Repeats `llvm-dlltool` invocation with `--temp-prefix`, `-t foo`, and `-tfoo`; DEF body is minimal with one export.
- Risks/study notes: Pure CLI-compatibility coverage.
