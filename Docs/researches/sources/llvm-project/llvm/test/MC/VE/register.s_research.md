# Research: sources/llvm-project/llvm/test/MC/VE/register.s

Source group: `group-006949-04ff1493ee7a`
Grouped report: `Docs/researches/groups/group-006949-04ff1493ee7a_research.md`

## `sources/llvm-project/llvm/test/MC/VE/register.s`
Tests VE symbolic scalar register aliases like `%fp`, `%sp`, `%sl`, `%tp`, `%got`, `%plt`, `%lr`, ensuring they assemble/disassemble to concrete `%sN` registers in code and object disassembly. Dependencies are register alias tables and branch/load syntax. Role is ABI-significant because these names surface in codegen and assembly source. Study note: this is one of the few VE files exercising human-friendly register names rather than raw `%sN`.
