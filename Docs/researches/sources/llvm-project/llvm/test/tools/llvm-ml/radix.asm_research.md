# Research: sources/llvm-project/llvm/test/tools/llvm-ml/radix.asm

Source group: `group-007184-94f788b37b34`
Grouped report: `Docs/researches/groups/group-007184-94f788b37b34_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-ml/radix.asm`
Purpose: tests numeric literal suffixes and dynamic `.radix` changes. Important symbols/configuration: binary/octal/decimal/hex suffixes (`b/y/o/q/d/t/h`), base switching to 2/9/12/16, and ambiguous cases where suffix meaning depends on current radix. Dependencies/integration: lexer/number parser with MASM radix rules. Risks/study notes: several examples document subtle precedence, e.g. `100b` under radix 12 is base-12, not binary.
