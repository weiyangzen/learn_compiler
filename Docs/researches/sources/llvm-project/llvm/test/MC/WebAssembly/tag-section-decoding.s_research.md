# Research: sources/llvm-project/llvm/test/MC/WebAssembly/tag-section-decoding.s

Source group: `group-006950-d619a330aa71`
Grouped report: `Docs/researches/groups/group-006950-d619a330aa71_research.md`

## `sources/llvm-project/llvm/test/MC/WebAssembly/tag-section-decoding.s`
Purpose: regression test for ULEB128 decoding of a tag signature index above 63. Important symbol is `my_exception`; sixty-four distinct signatures are forced ahead of `throw my_exception` so the TAG section must contain `TagTypes: [ 64 ]`. Risk: long boilerplate is intentional scaffolding and depends on signature deduplication not collapsing these dummy functypes. Study note: this is about section decoding, not throw semantics.
