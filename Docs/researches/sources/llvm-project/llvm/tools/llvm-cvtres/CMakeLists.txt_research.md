# Research: sources/llvm-project/llvm/tools/llvm-cvtres/CMakeLists.txt

Source group: `group-007200-7776ac961884`
Grouped report: `Docs/researches/groups/group-007200-7776ac961884_research.md`

## `sources/llvm-project/llvm/tools/llvm-cvtres/CMakeLists.txt`
Defines the `llvm-cvtres` build. It links `BinaryFormat`, `Object`, `Option`, and `Support`; tablegens `Opts.inc` from `Opts.td`; and builds a single tool source. Integration role is standard LLVM option-table based tool setup. Study note: option parsing is generated, so `Opts.td` and `llvm-cvtres.cpp` must be read together.
