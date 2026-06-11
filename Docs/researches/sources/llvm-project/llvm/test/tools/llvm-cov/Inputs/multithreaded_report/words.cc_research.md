# Research: sources/llvm-project/llvm/test/tools/llvm-cov/Inputs/multithreaded_report/words.cc

Source group: `group-006995-279afcb62dbd`
Grouped report: `Docs/researches/groups/group-006995-279afcb62dbd_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-cov/Inputs/multithreaded_report/words.cc`
`loopWords()` mirrors `loopBytes()` but iterates over all `uint16_t` values, making it the heavier companion workload. It helps stress multithreaded report aggregation over larger execution counts.
