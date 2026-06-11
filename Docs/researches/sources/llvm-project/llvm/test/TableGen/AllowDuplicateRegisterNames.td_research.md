# Research: sources/llvm-project/llvm/test/TableGen/AllowDuplicateRegisterNames.td

Source group: `group-006988-4803ef3cefc8`
Grouped report: `Docs/researches/groups/group-006988-4803ef3cefc8_research.md`

## `sources/llvm-project/llvm/test/TableGen/AllowDuplicateRegisterNames.td`
Purpose: verify asm matcher generation when multiple registers share the same printed name and alt-name support is enabled. Important symbols are `AllowDuplicateRegisterNames = 1`, `ShouldEmitMatchRegisterAltName = 1`, duplicated `r0..r3`/`x0..x3`, and checked `MatchRegisterName` / `MatchRegisterAltName` code. Study note: generator resolves ambiguity by returning the first matching register definition.
