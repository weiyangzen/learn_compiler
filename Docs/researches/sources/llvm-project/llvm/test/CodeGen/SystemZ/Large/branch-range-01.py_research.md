# Research: sources/llvm-project/llvm/test/CodeGen/SystemZ/Large/branch-range-01.py

Source group: `group-006706-8cd5d286ab16`
Grouped report: `Docs/researches/groups/group-006706-8cd5d286ab16_research.md`

## `sources/llvm-project/llvm/test/CodeGen/SystemZ/Large/branch-range-01.py`
Generates a large CFG to test conditional branch relaxation when code size alone pushes branches out of range. Key knobs are `branch_blocks = 10` and `main_size = 0xFFD8`; the IR structure deliberately creates forward and backward branches around a long main block so FileCheck can distinguish short vs long forms and document the conservative algorithm’s extra-long branches.
