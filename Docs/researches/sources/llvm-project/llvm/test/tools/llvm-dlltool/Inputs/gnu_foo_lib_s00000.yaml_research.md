# Research: sources/llvm-project/llvm/test/tools/llvm-dlltool/Inputs/gnu_foo_lib_s00000.yaml

Source group: `group-006996-22991af24aea`
Grouped report: `Docs/researches/groups/group-006996-22991af24aea_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-dlltool/Inputs/gnu_foo_lib_s00000.yaml`
- Purpose/role: COFF YAML fixture for a GNU import-library symbol/thunk member.
- Key content: `.text` contains `jmp [__imp__func1]`-style bytes with relocation into `.idata$5`; `.idata$6` stores hint/name `func1`; exports `_func1`, `__imp__func1`, and references `__head_foo_lib`.
- Risks/study notes: ABI-heavy; useful for studying how thunk code and import name table entries are represented in raw COFF YAML.
