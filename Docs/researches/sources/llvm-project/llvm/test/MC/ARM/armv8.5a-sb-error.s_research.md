# Research: sources/llvm-project/llvm/test/MC/ARM/armv8.5a-sb-error.s

Source group: `group-006903-a84790245c15`
Grouped report: `Docs/researches/groups/group-006903-a84790245c15_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/armv8.5a-sb-error.s`
Purpose: A32 version of the `sb` non-predicable diagnostic. Important config: `sbeq` under `armv8` with `+sb`; integration role: checks condition-code rejection outside Thumb IT syntax; study note: this isolates the A32 message shape.
