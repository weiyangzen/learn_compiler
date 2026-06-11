# Research: sources/llvm-project/llvm/test/tools/llvm-symbolizer/frame-fortran.s

Source group: `group-007190-8eb03835dac4`
Grouped report: `Docs/researches/groups/group-007190-8eb03835dac4_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-symbolizer/frame-fortran.s`
Purpose: regression for `llvm-symbolizer FRAME` on DWARF emitted from a tiny Fortran function, even though the file/debug paths are intentionally `example.cpp`. Important symbols are `foo_`/`foo`, local/formal `array`, and a stack location encoded as `DW_OP_fbreg -24`; the debug info also carries an array type with explicit bounds. Dependencies are `llvm-mc`, `llvm-symbolizer`, x86 target support, and FileCheck. Integration role is verifying that frame-variable extraction works across compiler/language quirks; the main risk is brittleness from hand-preserved DWARF bytes and misleading source-language/file naming.
