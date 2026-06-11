# Research: sources/llvm-project/llvm/test/MC/ARM/arm-memory-instructions-immediate.s

Source group: `group-006902-a5ceac068004`
Grouped report: `Docs/researches/groups/group-006902-a5ceac068004_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/arm-memory-instructions-immediate.s`
- Purpose/config: ARM load/store immediate-expression test using local-label arithmetic like `(1b - 0b)` and `(0b - 1b)`.
- Key coverage/integration/risk: confirms symbolic expressions are folded into signed immediates for `ldr/ldrb/str/strb`, while a bare label operand in the error mode is rejected as an unsupported relocation; protects expression folding vs relocation fallback.
