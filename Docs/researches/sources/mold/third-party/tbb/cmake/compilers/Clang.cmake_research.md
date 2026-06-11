# Research: sources/mold/third-party/tbb/cmake/compilers/Clang.cmake

Source group: `group-007394-3b40bb833607`
Grouped report: `Docs/researches/groups/group-007394-3b40bb833607_research.md`

## `sources/mold/third-party/tbb/cmake/compilers/Clang.cmake`
General Clang profile covering Emscripten, Apple, Windows-via-`MSVC.cmake`, and ELF platforms. Important outputs are symbol export style, warning policy, hardening flags (`-Wformat-security`, stack protector, RELRO/NOW, `_FORTIFY_SOURCE`), x86 ISA flags, and IPO flags. Study note: it is a base profile reused by `IntelLLVM.cmake`, so changes here affect more than plain Clang builds.
