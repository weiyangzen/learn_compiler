# Research: sources/llvm-project/llvm/test/MC/AArch64/LSFE/directive-cpu-negative.s

Source group: `group-006712-011eff3faa1b`
Grouped report: `Docs/researches/groups/group-006712-011eff3faa1b_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/LSFE/directive-cpu-negative.s`
Negative `.cpu generic+nolsfe` regression showing CPU feature strings can explicitly turn LSFE off after `generic+lsfe`. The key behavior is the final instruction rejection, not the textual form of the CPU string itself. Integration role is CPU-string feature resolution.
