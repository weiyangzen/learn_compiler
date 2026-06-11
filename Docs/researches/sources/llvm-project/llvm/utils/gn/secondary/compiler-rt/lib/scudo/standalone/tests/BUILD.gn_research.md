# Research: sources/llvm-project/llvm/utils/gn/secondary/compiler-rt/lib/scudo/standalone/tests/BUILD.gn

Source group: `group-007288-cef2409f4db8`
Grouped report: `Docs/researches/groups/group-007288-cef2409f4db8_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/compiler-rt/lib/scudo/standalone/tests/BUILD.gn`
Defines four unittest targets for Scudo runtime, C wrapper, C++ wrapper, and hooks behavior, all built with `-DSCUDO_DEBUG=1` and a custom main. Dependencies map directly onto the standalone source sets, with a Clang-only suppression for mismatched new/delete in the C++ wrapper tests; integration role is runtime verification, and study should focus on how each test target slices runtime surface area.
