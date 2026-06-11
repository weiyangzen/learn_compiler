# Research: sources/llvm-project/llvm/test/tools/dsymutil/Inputs/frame.c

Source group: `group-006994-029c6c52739a`
Grouped report: `Docs/researches/groups/group-006994-029c6c52739a_research.md`

## `sources/llvm-project/llvm/test/tools/dsymutil/Inputs/frame.c`
Purpose: small C source for frame/unwind-related dsymutil fixtures. Important symbols: `bar` takes a local `var` and passes its address to `foo`; `baz` wraps `bar`. Integration: provides stack-frame-rich debug info with minimal code. Risks/study notes: local-address escape is likely why this source exists.
