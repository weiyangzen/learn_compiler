# Research: sources/llvm-project/llvm/test/tools/llvm-cxxdump/X86/sym-size.s

Source group: `group-006996-22991af24aea`
Grouped report: `Docs/researches/groups/group-006996-22991af24aea_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-cxxdump/X86/sym-size.s`
- Purpose/role: Tests `llvm-cxxdump` symbol-size decoding for MSVC-style RTTI/vftable-related mangled names and aliases on x86_64 COFF.
- Key content: Assembles `.rdata` globals with consecutive `.long` values; `??_8XYZ` is an alias to `??_8C@@7B@`. FileCheck expects element-wise offsets like `[0]`, `[4]`, `[8]`.
- Risks/study notes: ABI-focused fixture; correctness depends on interpreting special mangled names and symbol aliasing, not instruction execution.
