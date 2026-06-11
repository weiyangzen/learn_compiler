# Research: sources/llvm-project/llvm/test/CodeGen/SystemZ/Large/large-ada-02.py

Source group: `group-006706-8cd5d286ab16`
Grouped report: `Docs/researches/groups/group-006706-8cd5d286ab16_research.md`

## `sources/llvm-project/llvm/test/CodeGen/SystemZ/Large/large-ada-02.py`
Variant of the large-ADA test that forces register `r8` through inline asm so the address materialization uses `algfi` followed by `la 8,0(8)`. It depends on register allocation behavior plus the same huge call fanout as the previous test; risk is that register forcing via inline asm is fragile.
