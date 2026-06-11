# Research: sources/llvm-project/llvm/test/MC/WebAssembly/function-size-warning.s

Source group: `group-006950-d619a330aa71`
Grouped report: `Docs/researches/groups/group-006950-d619a330aa71_research.md`

## `sources/llvm-project/llvm/test/MC/WebAssembly/function-size-warning.s`
Purpose: compatibility test that legacy `.size` on function symbols is accepted but ignored with a warning. Important symbol is `foo`; the only semantic assertion is the diagnostic `warning: .size directive ignored for function symbols`. Risk: warning wording is pinned. Study note: it documents a migration behavior rather than emitted object structure.
