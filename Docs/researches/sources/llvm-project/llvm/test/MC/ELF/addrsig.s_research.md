# Research: sources/llvm-project/llvm/test/MC/ELF/addrsig.s

Source group: `group-006912-7917a35bf882`
Grouped report: `Docs/researches/groups/group-006912-7917a35bf882_research.md`

## `sources/llvm-project/llvm/test/MC/ELF/addrsig.s`
Purpose: validates `.addrsig`/`.addrsig_sym` emission, symbol indexing, and omission from split DWARF `.dwo`. Important symbols are `g1`, `g2`, `g3`, `local`, `.Llocal`, `.Lunseen`, `unseen`; integration is LLVM address-significance section emission, with risk around including unseen/local temporaries incorrectly or leaking `.llvm_addrsig` into `.dwo`.
