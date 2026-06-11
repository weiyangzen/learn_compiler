# Research: sources/llvm-project/llvm/utils/sort_includes.py

Source group: `group-007294-f01713591cf4`
Grouped report: `Docs/researches/groups/group-007294-f01713591cf4_research.md`

## `sources/llvm-project/llvm/utils/sort_includes.py`
- Purpose: rewrites the topmost include block of a source file into LLVM-style groups, mainly sorting `llvm/...` and related headers.
- Key symbols/config: `sort_includes()` skips `INPUTS/` and `test/` paths plus non-C/C++-ish extensions; it classifies includes into API, local, subproject, LLVM, and system buckets, then rewrites the block.
- Dependencies / risks / study notes: intentionally narrow and conservative, but still lossy: it deduplicates headers with `set()`, drops blank-line grouping/comments inside the include block, and only handles the first block; good as a cleanup helper, not a semantics-aware formatter.
