# Research: sources/llvm-project/llvm/test/CodeGen/SystemZ/Large/branch-range-05.py

Source group: `group-006706-8cd5d286ab16`
Grouped report: `Docs/researches/groups/group-006706-8cd5d286ab16_research.md`

## `sources/llvm-project/llvm/test/CodeGen/SystemZ/Large/branch-range-05.py`
Exercises 32-bit compare-immediate-and-branch range handling using `icmp slt` against constants. It is structurally the same range harness as the compare-and-branch tests, but the expected mnemonics are `cijl`/`chi + jgl`; useful for studying how immediate compare fusion degrades under distance pressure.
