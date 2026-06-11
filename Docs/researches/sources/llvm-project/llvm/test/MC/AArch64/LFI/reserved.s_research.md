# Research: sources/llvm-project/llvm/test/MC/AArch64/LFI/reserved.s

Source group: `group-006712-011eff3faa1b`
Grouped report: `Docs/researches/groups/group-006712-011eff3faa1b_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/LFI/reserved.s`
Negative LFI test asserting that reserved registers `x27`, `x28`, and `x25` cannot be modified directly or indirectly via loads, arithmetic, paired loads, or writeback addressing. The exact diagnostics make the reserved-register policy part of the user-visible assembler contract. Integration role is safety enforcement for the LFI ABI; study note: writeback on an address base counts as modifying the reserved register.
