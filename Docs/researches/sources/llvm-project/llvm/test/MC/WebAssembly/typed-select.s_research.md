# Research: sources/llvm-project/llvm/test/MC/WebAssembly/typed-select.s

Source group: `group-006950-d619a330aa71`
Grouped report: `Docs/researches/groups/group-006950-d619a330aa71_research.md`

## `sources/llvm-project/llvm/test/MC/WebAssembly/typed-select.s`
Purpose: encoding coverage for typed `select` across scalar and reference types, plus a multi-value select form. Important symbols are `select_i32/i64/f32/f64/funcref/externref/exnref/select_multi`; checks pin the `0x1c` encoding, vector length byte, and value-type codes. Risk: multi-value select is not common tool output, so this is mostly a round-trip stability test. Study note: the file makes clear that typed select carries an explicit result-type vector in the instruction stream.
