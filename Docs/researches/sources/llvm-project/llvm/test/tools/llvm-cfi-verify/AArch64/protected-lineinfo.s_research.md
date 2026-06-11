# Research: sources/llvm-project/llvm/test/tools/llvm-cfi-verify/AArch64/protected-lineinfo.s

Source group: `group-006995-279afcb62dbd`
Grouped report: `Docs/researches/groups/group-006995-279afcb62dbd_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-cfi-verify/AArch64/protected-lineinfo.s`
Self-contained protected AArch64 CFI fixture: `main` validates an indirect call target against `.L.cfi.jumptable` before `blr x8`, and DWARF line info maps the protected call to `tiny.cc:9`. It tests both disassembly analysis and source-line reporting; the jump-table aliasing via `.set _Z1av/_Z1bv` is the key implementation trick.
