# Research: sources/llvm-project/llvm/test/MC/PowerPC/directive-parse-err.s

Source group: `group-006929-0c4bf49306ad`
Grouped report: `Docs/researches/groups/group-006929-0c4bf49306ad_research.md`

## `sources/llvm-project/llvm/test/MC/PowerPC/directive-parse-err.s`
Error-counting parser test for several PowerPC directives: `.word`, `.llong`, `.tc`, `.machine`, `.abiversion`, and `.localentry`. It is carefully structured to ensure exactly one error per bad line and no false positives from end-of-line comments, so it protects directive parser recovery behavior.
