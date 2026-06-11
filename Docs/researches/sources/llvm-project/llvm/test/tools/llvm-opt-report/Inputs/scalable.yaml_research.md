# Research: sources/llvm-project/llvm/test/tools/llvm-opt-report/Inputs/scalable.yaml

Source group: `group-007186-007f186b4a90`
Grouped report: `Docs/researches/groups/group-007186-007f186b4a90_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-opt-report/Inputs/scalable.yaml`
Purpose: single `loop-vectorize` passed-remark fixture for `scalable.c`, notable for `VectorizationFactor: vscale x 4`. Integration role is ensuring report printers handle non-scalar VF text correctly. Risk is schema/pretty-print handling of non-integer values.
