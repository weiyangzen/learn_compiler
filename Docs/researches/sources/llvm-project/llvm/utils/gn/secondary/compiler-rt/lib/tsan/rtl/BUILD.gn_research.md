# Research: sources/llvm-project/llvm/utils/gn/secondary/compiler-rt/lib/tsan/rtl/BUILD.gn

Source group: `group-007288-cef2409f4db8`
Grouped report: `Docs/researches/groups/group-007288-cef2409f4db8_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/compiler-rt/lib/tsan/rtl/BUILD.gn`
Builds the ThreadSanitizer runtime, choosing `shared_library` on macOS and `static_library` elsewhere, plus a separate `tsan_cxx` static archive for non-macOS C++ pieces. Key items are output naming in Clang runtime directories, sanitizer/interception/UBSan deps, mandatory `-fPIE`, OS/arch-specific source selection including assembly stubs, and macOS weak-symbol/linker flags; this is a core ABI/runtime build file, and the visible risks are incomplete Windows support, several `FIXME`s around link deps/versioning, and significant platform divergence.
