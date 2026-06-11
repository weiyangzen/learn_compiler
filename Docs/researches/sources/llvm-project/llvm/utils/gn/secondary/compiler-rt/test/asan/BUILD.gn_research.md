# Research: sources/llvm-project/llvm/utils/gn/secondary/compiler-rt/test/asan/BUILD.gn

Source group: `group-007288-cef2409f4db8`
Grouped report: `Docs/researches/groups/group-007288-cef2409f4db8_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/compiler-rt/test/asan/BUILD.gn`
Creates the ASan-specific lit site config, a per-toolchain aggregation target, a supported-toolchain list, and the `check-asan` action that runs lit. Key knobs are host-dependent `ASAN_TEST_DYNAMIC`, dependencies on the ASan runtime, symbolizer/tools, and the convention that `check-asan` is always dirty and excluded from default builds; integration role is test orchestration, and study should note the strict split between building prerequisites and actually executing tests.
