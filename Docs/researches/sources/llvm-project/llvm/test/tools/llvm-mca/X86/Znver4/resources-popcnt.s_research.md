# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver4/resources-popcnt.s

Source group: `group-007180-ed80cfeb1280`
Grouped report: `Docs/researches/groups/group-007180-ed80cfeb1280_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver4/resources-popcnt.s`
Purpose: validates Znver4 `popcnt` scheduling for 16/32/64-bit register and memory forms.

Important symbols/configuration: same layout as `resources-lzcnt.s`; six instructions cover register and `(%rax)` operands.

Dependencies/integration: integer-popcount scheduling plus normal load-path resource accounting.

Observed model behavior: register forms are `1` uOp; `popcntw` throughput is `1.00`, while `popcntl/q` are `0.25`. Memory forms add `MayLoad`, latency `5`, and distributed AGU/LSU/load plus ALU pressure. The resource-pressure tables are structurally identical to `lzcnt`.

Risks/study notes: good paired reference with `lzcnt`; if only one changes in future, that may indicate opcode-specific model tuning or an accidental divergence.
