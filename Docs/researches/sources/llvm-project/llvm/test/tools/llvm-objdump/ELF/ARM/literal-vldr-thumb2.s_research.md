# Research: sources/llvm-project/llvm/test/tools/llvm-objdump/ELF/ARM/literal-vldr-thumb2.s

Source group: `group-007186-007f186b4a90`
Grouped report: `Docs/researches/groups/group-007186-007f186b4a90_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-objdump/ELF/ARM/literal-vldr-thumb2.s`
Purpose: Thumb2 version of the `vldr` literal-comment tests, again covering aligned/misaligned addresses and FP16 forms. Important config is `-triple=thumbv8a --mattr=+fullfp16`; symbols and `nop` placement create PC-base variation. Integration role is Thumb floating-point literal annotation; risk is mixed 16/32-bit instruction alignment math.
