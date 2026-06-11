# Research: sources/llvm-project/llvm/test/Object/Inputs/COFF/data-dir-out-of-bounds.yaml

Source group: `group-006986-b1835a1eca8f`
Grouped report: `Docs/researches/groups/group-006986-b1835a1eca8f_research.md`

## `sources/llvm-project/llvm/test/Object/Inputs/COFF/data-dir-out-of-bounds.yaml`
Purpose: canned COFF/PE input with a relocation data-directory RVA/size pair that points outside the actual `.reloc` section payload. Important visible config is the fully populated optional header plus `.text/.rdata/.data/.reloc` layout, especially `BaseRelocationTable.RelativeVirtualAddress: 14288` versus section placement. Study note: this is input data for negative or robustness tests elsewhere; the risk it models is PE data-directory bounds validation.
