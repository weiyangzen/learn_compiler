# Research: sources/llvm-project/llvm/test/tools/opt-viewer/Inputs/basic/or.yaml

Source group: `group-007192-76c02df5782a`
Grouped report: `Docs/researches/groups/group-007192-76c02df5782a_research.md`

## `sources/llvm-project/llvm/test/tools/opt-viewer/Inputs/basic/or.yaml`
Purpose: synthetic optimization-remark dataset consumed by opt-viewer. Important records: `Missed`, `Analysis`, and `Passed` for `inline`, `loop-unroll`, `loop-vectorize`, plus one multiline remark; debug locations span both `or.c` and `or.h`. Integration role: canonical input that drives all “basic” HTML golden outputs. Risk/study note: line/column coordinates are the binding contract; changing source files requires coordinated updates here and in HTML goldens.
