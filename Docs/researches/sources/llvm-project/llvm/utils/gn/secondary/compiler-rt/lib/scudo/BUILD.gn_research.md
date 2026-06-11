# Research: sources/llvm-project/llvm/utils/gn/secondary/compiler-rt/lib/scudo/BUILD.gn

Source group: `group-007288-cef2409f4db8`
Grouped report: `Docs/researches/groups/group-007288-cef2409f4db8_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/compiler-rt/lib/scudo/BUILD.gn`
This file is test orchestration only: it computes supported toolchains and exposes a `group("scudo")` that depends on Scudo standalone unit tests for each one. Its main symbols are `supported_toolchains` and the loop adding four test targets; integration role is coverage aggregation, and the risk is that runtime build coverage is elsewhere, so this target alone is not evidence that Scudo libraries are emitted.
