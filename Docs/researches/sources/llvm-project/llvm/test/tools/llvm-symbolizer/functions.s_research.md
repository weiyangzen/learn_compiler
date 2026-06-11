# Research: sources/llvm-project/llvm/test/tools/llvm-symbolizer/functions.s

Source group: `group-007190-8eb03835dac4`
Grouped report: `Docs/researches/groups/group-007190-8eb03835dac4_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-symbolizer/functions.s`
Purpose: tests CLI behavior for function-name rendering modes in `llvm-symbolizer`: default/linkage, `short`, `none`, and the malformed no-`=` spelling. Important symbols are linkage name `_Z3fooi`, short name `foo`, and the RUN lines that distinguish `-f=linkage`, `-f=short`, `-f=none`, and `-f none`. Dependencies are x86 object generation and function-name selection logic. Integration role is CLI contract coverage; risk is mostly option-parsing regressions rather than DWARF decoding.
