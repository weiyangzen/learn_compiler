# Research: sources/llvm-project/llvm/test/MC/ARM/directive_parsing.s

Source group: `group-006905-e6206250e932`
Grouped report: `Docs/researches/groups/group-006905-e6206250e932_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/directive_parsing.s`
Purpose: large parser regression suite ensuring many ARM directives reject trailing junk but accept end-of-line comments. Important symbols span `.word/.short/.hword`, mode directives, unwind directives, `.arch_extension`, `.thumb_set`, `.eabi_attribute`, `.inst*`, `.object_arch`, and `.tlsdescseq`; integration is tokenization and end-of-statement handling across the ARM directive surface; risk is high brittleness but excellent coverage of lexer/parser boundaries.
