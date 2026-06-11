# Research: sources/llvm-project/llvm/utils/gn/secondary/compiler-rt/test/lsan/BUILD.gn

Source group: `group-007288-cef2409f4db8`
Grouped report: `Docs/researches/groups/group-007288-cef2409f4db8_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/compiler-rt/test/lsan/BUILD.gn`
Creates LSan test config in ASan mode only (`LSAN_LIT_TEST_MODE=AddressSanitizer`), groups toolchain prerequisites, and defines `check-lsan`. It depends on ASan, LSan common sources, profile runtime, and usual lit tools; the visible risk is another likely label typo in `check-lsan`, which queries `:lit_site_cfg($toolchain)` even though the config target here is `asan_mode_cfg`.
