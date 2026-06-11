# Research: sources/mold/third-party/tbb/examples/parallel_for/tachyon/src/parse.hpp

Source group: `group-007397-f86be085532b`
Grouped report: `Docs/researches/groups/group-007397-f86be085532b_research.md`

## `sources/mold/third-party/tbb/examples/parallel_for/tachyon/src/parse.hpp`
Parser API and internal declarations. Publicly exports parse error flags and `readmodel(char*, SceneHandle)`; under `PARSE_INTERNAL` it defines `RotMat`, texture-table types, and all `Get*` helper prototypes. Integration role is scene ingestion for `main.cpp`. Study note: `GetMGFFile()` is declared internally but absent from the provided implementation.
