# Research: sources/llvm-project/llvm/utils/gn/secondary/lld/test/BUILD.gn

Source group: `group-007288-cef2409f4db8`
Grouped report: `Docs/researches/groups/group-007288-cef2409f4db8_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/lld/test/BUILD.gn`
Defines a reusable `write_lit_cfg` template, generates main/unit lit configs, gathers all test prerequisites, and wires `check-lld`. Important integration points are lit path embedding, host-dependent `SHLIBDIR`, tool dependencies across LLVM/lld, and feature flags for DIA/XML/threads/zlib/zstd; risks are mostly config fidelity and the amount of behavior mirrored from CMake.
