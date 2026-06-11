# Research: sources/llvm-project/llvm/test/MC/Hexagon/not_found.s

Source group: `group-006915-5e8ca2aa694d`
Grouped report: `Docs/researches/groups/group-006915-5e8ca2aa694d_research.md`

## `sources/llvm-project/llvm/test/MC/Hexagon/not_found.s`
Harness test for missing input file handling. It runs `llvm-mc` on `junk123.s` and checks the platform error string via `%errc_ENOENT`; integration role is CLI diagnostic coverage. Risk is environment-specific errno text, mitigated by Lit substitution.
