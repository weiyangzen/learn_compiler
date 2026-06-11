# Research: sources/llvm-project/llvm/test/MC/Hexagon/new-value-check.s

Source group: `group-006915-5e8ca2aa694d`
Grouped report: `Docs/researches/groups/group-006915-5e8ca2aa694d_research.md`

## `sources/llvm-project/llvm/test/MC/Hexagon/new-value-check.s`
Diagnostic test for strict versus relaxed new-value producer/consumer validation. Key configuration is dual `RUN` lines with and without `-relax-nv-checks`, plus scenarios for opposite predicate sense, FPU-as-producer prohibition, predicated vs unconditional consumers, and valid identical-predicate cases; it depends on precise diagnostic notes and errors. Risk is high sensitivity to line numbers and diagnostic phrasing; study it as the semantic ruleset for `rX.new`.
