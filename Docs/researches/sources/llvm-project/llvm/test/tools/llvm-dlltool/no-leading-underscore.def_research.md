# Research: sources/llvm-project/llvm/test/tools/llvm-dlltool/no-leading-underscore.def

Source group: `group-006996-22991af24aea`
Grouped report: `Docs/researches/groups/group-006996-22991af24aea_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-dlltool/no-leading-underscore.def`
- Purpose/role: Tests i386 import-library generation with `--no-leading-underscore` plus `--kill-at`.
- Key content: Exports `func`, alias `alias == func`, and decorated stdcall-style `DecoratedFunction@4`; checks ensure symbols omit the usual leading underscore.
- Risks/study notes: Good specimen for MinGW-style name customization and alias behavior under altered decoration rules.
