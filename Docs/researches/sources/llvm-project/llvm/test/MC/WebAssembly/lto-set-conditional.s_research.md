# Research: sources/llvm-project/llvm/test/MC/WebAssembly/lto-set-conditional.s

Source group: `group-006950-d619a330aa71`
Grouped report: `Docs/researches/groups/group-006950-d619a330aa71_research.md`

## `sources/llvm-project/llvm/test/MC/WebAssembly/lto-set-conditional.s`
Purpose: parser smoke test for `.lto_set_conditional`. Important symbols are alias pair `a`/`a.new`; the file intentionally has no `FileCheck` because success means “does not crash while parsing”. Risk: weak semantic coverage, strong regression value for parser stability. Study note: `.type a.new,@function` and a real body exist only to keep the symbol graph minimally well-formed.
