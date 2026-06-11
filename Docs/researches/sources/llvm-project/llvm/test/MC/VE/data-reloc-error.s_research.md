# Research: sources/llvm-project/llvm/test/MC/VE/data-reloc-error.s

Source group: `group-006949-04ff1493ee7a`
Grouped report: `Docs/researches/groups/group-006949-04ff1493ee7a_research.md`

## `sources/llvm-project/llvm/test/MC/VE/data-reloc-error.s`
Negative VE data-relocation test showing unsupported relocation widths: `.byte`, `.2byte`, and PC-relative `.8byte` against `_GLOBAL_OFFSET_TABLE_`. Dependencies are object writer relocation-size checks and GOT symbol special handling; role is guarding error diagnostics for invalid data relocation requests. Study note: the comment explains why `_GLOBAL_OFFSET_TABLE_` is chosen: it forces GOT allocation behavior without extra file context.
