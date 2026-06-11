# Research: sources/llvm-project/llvm/utils/gn/secondary/lld/COFF/BUILD.gn

Source group: `group-007288-cef2409f4db8`
Grouped report: `Docs/researches/groups/group-007288-cef2409f4db8_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/lld/COFF/BUILD.gn`
Builds the COFF linker backend as `lldCOFF`, with a generated options parser via TableGen. Dependencies pull in common LLD infrastructure plus LLVM binary/object/debug/PDB/LTO/Windows support; integration-wise this is one backend linked into the `lld` driver, and the main study focus is the Windows-heavy dependency surface.
