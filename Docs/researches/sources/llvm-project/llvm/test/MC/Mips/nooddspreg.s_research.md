# Research: sources/llvm-project/llvm/test/MC/Mips/nooddspreg.s

Source group: `group-006928-25304bc82d8c`
Grouped report: `Docs/researches/groups/group-006928-25304bc82d8c_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/nooddspreg.s`
- Purpose/coverage: positive assembly/object test for `.module nooddspreg`, verifying emitted assembly, exact `.MIPS.abiflags` bytes, and ABI rejection on N32/N64 where the directive is not allowed.
- Notes: This complements the command-line nooddspreg test by covering source-level directive handling. The invalid message explicitly names the ABI precondition, which is useful when debugging frontend state vs target ABI resolution.
