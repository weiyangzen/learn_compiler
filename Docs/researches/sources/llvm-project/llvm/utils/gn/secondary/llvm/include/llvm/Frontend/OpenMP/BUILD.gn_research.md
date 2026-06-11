# Research: sources/llvm-project/llvm/utils/gn/secondary/llvm/include/llvm/Frontend/OpenMP/BUILD.gn

Source group: `group-007288-cef2409f4db8`
Grouped report: `Docs/researches/groups/group-007288-cef2409f4db8_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/llvm/include/llvm/Frontend/OpenMP/BUILD.gn`
Generates OpenMP directive includes, with `OMPh` for public header inclusion and `OMP` for implementation, then re-exports them through `public_tablegen`. The study note is that the GN file is careful about public-header dependency propagation.
