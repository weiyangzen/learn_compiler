# Research: sources/llvm-project/llvm/test/MC/LoongArch/Directives/data.s

Source group: `group-006915-5e8ca2aa694d`
Grouped report: `Docs/researches/groups/group-006915-5e8ca2aa694d_research.md`

## `sources/llvm-project/llvm/test/MC/LoongArch/Directives/data.s`
Directive/data-layout test for `.byte/.half/.word/.dword` and aliases like `.2byte`, `.short`, `.long`, `.8byte`. It checks both printed assembly normalization and emitted little-endian bytes, while the error block validates literal-range diagnostics; integration role is data directive semantics. Risk is endianness awareness and range wording, both explicit in the checks.
