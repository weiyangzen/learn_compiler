# Research: sources/llvm-project/llvm/test/MC/Mips/bopt-directive.s

Source group: `group-006919-94d5407765a3`
Grouped report: `Docs/researches/groups/group-006919-94d5407765a3_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/bopt-directive.s`
Purpose: documents and tests unsupported `.set bopt` handling. Important symbols/configuration: `.set bopt` must warn, `.set nobopt` is accepted, and output still contains the `nop`. Integration role: parser-acceptance plus diagnostic test for legacy directives the integrated assembler does not implement; risk is hard failure instead of warning or unrecognized syntax.
