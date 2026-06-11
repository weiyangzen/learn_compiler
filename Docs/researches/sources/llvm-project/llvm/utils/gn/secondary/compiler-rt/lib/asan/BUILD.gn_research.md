# Research: sources/llvm-project/llvm/utils/gn/secondary/compiler-rt/lib/asan/BUILD.gn

Source group: `group-007287-6f405422c993`
Grouped report: `Docs/researches/groups/group-007287-6f405422c993_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/compiler-rt/lib/asan/BUILD.gn`
Builds ASan components, including shared/static runtimes, C++ add-on libs, preinit objects, Windows runtime thunks, and host-toolchain ignorelist copying. Important config includes OS-specific output names, `ASAN_DYNAMIC`, Windows CRT/thunk defines, Android/macOS linker flags, and split source sets (`cxx_sources`, `static_sources`, `preinit_sources`). Integration role is full AddressSanitizer runtime packaging; risk is extreme platform/linker-specific behavior.
