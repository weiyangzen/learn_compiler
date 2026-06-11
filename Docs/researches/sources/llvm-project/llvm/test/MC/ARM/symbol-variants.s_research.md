# Research: sources/llvm-project/llvm/test/MC/ARM/symbol-variants.s

Source group: `group-006909-b78c77b60b9a`
Grouped report: `Docs/researches/groups/group-006909-b78c77b60b9a_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/symbol-variants.s`
Large relocation-variant test for ARM and Thumb object emission. It covers empty/default, `NONE`, `PLT`, `GOT`, `GOTOFF`, several TLS forms (`TPOFF`, `TLSGD`, `TLSLDO`, `TLSCALL`, `TLSDESC`, `TLSLDM`), `TARGET1/2`, `PREL31`, relative expressions, `_GLOBAL_OFFSET_TABLE_`, and `GOT_PREL`. This is a key integration file for ARM target-expression lowering and symbol-table TLS typing.
