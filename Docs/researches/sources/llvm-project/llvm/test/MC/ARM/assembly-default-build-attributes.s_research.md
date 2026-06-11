# Research: sources/llvm-project/llvm/test/MC/ARM/assembly-default-build-attributes.s

Source group: `group-006903-a84790245c15`
Grouped report: `Docs/researches/groups/group-006903-a84790245c15_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/assembly-default-build-attributes.s`
Purpose: checks `-arm-add-build-attributes` emits default hardware `.eabi_attribute` and `.fpu` directives derived from the selected target. Important config: multiple triples (`armv7a`, `armv6m`, `armv7m`, `armv8m.*`) plus explicit `-mcpu=cortex-a15`; integration role: assembler-side ELF build-attribute generation; risk/study note: this is ABI-relevant and intentionally partial, focused on default target-derived attributes rather than exhaustive attribute correctness.
