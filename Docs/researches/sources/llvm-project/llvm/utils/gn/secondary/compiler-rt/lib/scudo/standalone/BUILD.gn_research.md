# Research: sources/llvm-project/llvm/utils/gn/secondary/compiler-rt/lib/scudo/standalone/BUILD.gn

Source group: `group-007288-cef2409f4db8`
Grouped report: `Docs/researches/groups/group-007288-cef2409f4db8_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/compiler-rt/lib/scudo/standalone/BUILD.gn`
Builds Scudo standalone runtime pieces as three source sets plus a public config. Important settings are `scudo_cflags` (`-Werror=conversion`, `-nostdinc++`), CPU-specific CRC/SSE flags, Android `-fno-emulated-tls`, and exported include dirs via `scudo_config`; integration-wise `sources`, `c_wrapper_sources`, and `cxx_wrapper_sources` are the runtime core and wrapper layers consumed by tests and higher-level packaging, with risk around architecture-specific codegen flags and the deliberately freestanding C++ environment.
