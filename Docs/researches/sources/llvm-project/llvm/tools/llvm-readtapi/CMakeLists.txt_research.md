# Research: sources/llvm-project/llvm/tools/llvm-readtapi/CMakeLists.txt

Source group: `group-007215-a9f07bad0efa`
Grouped report: `Docs/researches/groups/group-007215-a9f07bad0efa_research.md`

## `sources/llvm-project/llvm/tools/llvm-readtapi/CMakeLists.txt`
- Purpose: build definition for `llvm-readtapi`.
- Key symbols/config: links `BinaryFormat`, `Object`, `Support`, `Option`, `TextAPI`, and `TextAPIBinaryReader`; generates `TapiOpts.inc` from `TapiOpts.td`; builds `llvm-readtapi.cpp` and `DiffEngine.cpp`; optional `readtapi` symlink.
- Integration, risks, study notes: shows the tool is a thin driver over TextAPI libraries with generated option parsing; no extra support libraries are declared here.
