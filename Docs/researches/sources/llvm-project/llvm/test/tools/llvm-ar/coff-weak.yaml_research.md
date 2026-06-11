# Research: sources/llvm-project/llvm/test/tools/llvm-ar/coff-weak.yaml

Source group: `group-006995-279afcb62dbd`
Grouped report: `Docs/researches/groups/group-006995-279afcb62dbd_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-ar/coff-weak.yaml`
COFF archive-index test containing undefined, weak-external-search-alias, weak-search-library, and weak-search-nolibrary symbols. The expected archive map includes only `WeakSearchAlias`, so the study point is how `llvm-ar`/`llvm-nm` choose searchable weak externals.
