# Research: sources/llvm-project/llvm/test/CodeGen/SystemZ/Large/branch-range-13.py

Source group: `group-006706-8cd5d286ab16`
Grouped report: `Docs/researches/groups/group-006706-8cd5d286ab16_research.md`

## `sources/llvm-project/llvm/test/CodeGen/SystemZ/Large/branch-range-13.py`
Stress test for inline assembly sizing in long-branch relaxation. It emits 11,000 identical `tail call asm` operations in a self-loop block so the branch across the block must be relaxed correctly; risk is that any change in asm size modeling breaks the `jg` expectation.
