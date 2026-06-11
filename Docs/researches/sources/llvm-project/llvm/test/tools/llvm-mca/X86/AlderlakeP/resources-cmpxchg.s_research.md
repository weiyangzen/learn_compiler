# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/AlderlakeP/resources-cmpxchg.s

Source group: `group-007083-1b8dd57a3672`
Grouped report: `Docs/researches/groups/group-007083-1b8dd57a3672_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/AlderlakeP/resources-cmpxchg.s`
- Purpose/integration: validates heavy atomic-like compare-exchange forms `cmpxchg8b`, `cmpxchg16b`, and their `lock`-prefixed spellings; all forms are marked `MayLoad` and `MayStore`, with very large uOp counts and wide port pressure, and `lock` does not change the modeled instruction-table numbers here.
- Risks/study notes: the equality between locked and unlocked modeled costs is itself a notable contract in this file; if backend modeling starts distinguishing bus-lock semantics or serialization more explicitly, this test will need coordinated updates.
