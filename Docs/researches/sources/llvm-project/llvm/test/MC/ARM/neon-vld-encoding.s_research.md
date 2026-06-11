# Research: sources/llvm-project/llvm/test/MC/ARM/neon-vld-encoding.s

Source group: `group-006908-315ad755b6f6`
Grouped report: `Docs/researches/groups/group-006908-315ad755b6f6_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/neon-vld-encoding.s`
Purpose: very broad load-instruction encoding suite for NEON structured loads `vld1`/`vld2`/`vld3`/`vld4`, covering plain vector loads, post-increment and writeback forms, lane loads, duplicate-to-all-lanes loads, register-list/range syntax, `q`-register aliases, and legacy alignment syntax acceptance. Important symbols/config: `RUN` uses `armv7-apple-darwin`; checks assert both canonical printing and exact bytes for alignment qualifiers like `[r0:64]`, register post-index forms `, r5`, and canonical expansion of `q` lists into `d` subregister lists. Dependencies/integration: this is a major parser/encoder integration test touching register list parsing, alignment specifiers, lane syntax, address writeback semantics, alias size suffixes (`p/u/i/f`), and structured-load opcode families. Risks/study notes: it is extensive and likely guards many historical parser bugs; because it is positive-only, illegal spacing/list/alignment combinations beyond the explicitly accepted legacy `[, :]` form are not explored.
