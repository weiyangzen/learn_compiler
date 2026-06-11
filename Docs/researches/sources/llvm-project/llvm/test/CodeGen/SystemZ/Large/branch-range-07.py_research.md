# Research: sources/llvm-project/llvm/test/CodeGen/SystemZ/Large/branch-range-07.py

Source group: `group-006706-8cd5d286ab16`
Grouped report: `Docs/researches/groups/group-006706-8cd5d286ab16_research.md`

## `sources/llvm-project/llvm/test/CodeGen/SystemZ/Large/branch-range-07.py`
Generates nested counted loops to test when `BRCT` remains in range and when the backend must fall back to `AHI` plus long branch. Key parameters are `branch_blocks = 8` and `main_size = 0xFFD8`; the phis and loop nesting are intentionally shaped so loop 6 is just in range and loop 7 is not.
