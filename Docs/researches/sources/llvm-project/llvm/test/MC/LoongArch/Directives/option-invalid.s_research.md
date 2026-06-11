# Research: sources/llvm-project/llvm/test/MC/LoongArch/Directives/option-invalid.s

Source group: `group-006915-5e8ca2aa694d`
Grouped report: `Docs/researches/groups/group-006915-5e8ca2aa694d_research.md`

## `sources/llvm-project/llvm/test/MC/LoongArch/Directives/option-invalid.s`
Negative parser test for malformed `.option` directives and stack misuse of `.option pop`. It covers missing identifiers, unknown options (warning), and extra trailing tokens, integrating as directive syntax/stack-state validation. Risk is that warnings and errors coexist; the file documents both.
