# Research: sources/llvm-project/llvm/utils/gn/secondary/compiler-rt/test/hwasan/BUILD.gn

Source group: `group-007288-cef2409f4db8`
Grouped report: `Docs/researches/groups/group-007288-cef2409f4db8_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/compiler-rt/test/hwasan/BUILD.gn`
Builds HWASan lit config, including Android-specific push lists for the shared runtime and `llvm-symbolizer`, then wires host/stage2 toolchain coverage and `check-hwasan`. Key integration points are `hwasan_preinit`, `hwasan_shared`, `lit_common_configured`, and conditional host-vs-target symbolizer dependency selection; risk centers on cross-device test plumbing and the Android path assumptions embedded in the config string.
