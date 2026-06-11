# Research: sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/debug-names-find.s

Source group: `group-006998-4e0b67c5dafa`
Grouped report: `Docs/researches/groups/group-006998-4e0b67c5dafa_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/debug-names-find.s`
- Purpose/role: positive lookup test for `.debug_names` across two compile units and both hashed and hashless name-index contributions.
- Key points: CU0 indexes `bar`, `foo`, and mangled `_Z3foov`; CU1 indexes `baz`/`bazz` without buckets. Risk/study note: it shows `-find` must search multiple contributions and map names back to DIE offsets correctly.
