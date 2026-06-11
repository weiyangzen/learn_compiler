# Research: sources/llvm-project/llvm/test/tools/llvm-dlltool/lit.local.cfg

Source group: `group-006996-22991af24aea`
Grouped report: `Docs/researches/groups/group-006996-22991af24aea_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-dlltool/lit.local.cfg`
- Purpose/role: Treats `.def` files as tests in this directory.
- Key content: `config.suffixes.add(".def")`.
- Risks/study notes: Minimal lit configuration; no target gating.
