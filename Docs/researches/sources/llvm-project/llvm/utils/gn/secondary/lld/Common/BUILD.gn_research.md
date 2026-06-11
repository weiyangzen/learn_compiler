# Research: sources/llvm-project/llvm/utils/gn/secondary/lld/Common/BUILD.gn

Source group: `group-007288-cef2409f4db8`
Grouped report: `Docs/researches/groups/group-007288-cef2409f4db8_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/lld/Common/BUILD.gn`
Defines shared LLD support code and VCS version generation, exporting generated version headers through a public dep. It integrates with every LLD backend and the main driver; risk is low, but `Version.h`’s inclusion of generated files means include-config propagation must stay correct.
