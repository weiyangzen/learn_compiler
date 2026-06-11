# Research: sources/llvm-project/llvm/test/MC/ARM/arm_instructions.s

Source group: `group-006903-a84790245c15`
Grouped report: `Docs/researches/groups/group-006903-a84790245c15_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/arm_instructions.s`
Purpose: compact smoke test spanning unrelated A32 instructions and aliases, from `trap` and `bx` to NEON (`vqdmull`), coprocessor ops, `bfi`, `bkpt`, `cpsie`, and negative-zero formatting in `strh`. Important config: `cortex-a8`, `-show-encoding`, and single `ALL`/`CHECK` streams; integration role: broad parser/printer/encoder sanity coverage; study note: useful as a quick “does the assembler basically work” file rather than a deep semantic test.
