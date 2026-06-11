# Research: sources/llvm-project/llvm/test/tools/llvm-ar/no-symtab.yaml

Source group: `group-006995-279afcb62dbd`
Grouped report: `Docs/researches/groups/group-006995-279afcb62dbd_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-ar/no-symtab.yaml`
Format-agnostic archive test for `rcS` archives without symbol tables, built from a tiny ELF object with one global `symbol`. The expected behavior is simply that `llvm-nm --print-armap` prints no archive map.
