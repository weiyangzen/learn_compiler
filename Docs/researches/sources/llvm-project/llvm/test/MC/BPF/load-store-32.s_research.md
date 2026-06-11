# Research: sources/llvm-project/llvm/test/MC/BPF/load-store-32.s

Source group: `group-006911-5f71230b9990`
Grouped report: `Docs/researches/groups/group-006911-5f71230b9990_research.md`

## `sources/llvm-project/llvm/test/MC/BPF/load-store-32.s`
Focused BPF test showing how `+alu32` changes disassembly of 8/16/32-bit loads/stores from `rN` to `wN`, while base MC still accepts the same syntax. Integration role is feature-sensitive pretty-printing and operand width semantics.
