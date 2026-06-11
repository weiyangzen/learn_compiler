# Research: sources/mold/third-party/xxhash/.github/workflows/ci.yml

Source group: `group-007423-1e7f1ffed35a`
Grouped report: `Docs/researches/groups/group-007423-1e7f1ffed35a_research.md`

## `sources/mold/third-party/xxhash/.github/workflows/ci.yml`
- Purpose: primary CI matrix for xxHash covering native Linux/macOS/Windows builds, wasm/asm.js, cross-compiled QEMU execution, unofficial CMake build, sanitizers, valgrind, cppcheck, and CLI/runtime tests.
- Important symbols/config: large job matrixes (`xxhash-c-compilers`, `ubuntu-consistency`, `ubuntu-wasm`, `qemu-consistency`, `windows-visualc-general`, `windows-msys2-general`); global concurrency cancellation; many builds force `-Werror`; vector-path tests set `XXH_VECTOR` or `DISPATCH`.
- Dependencies/integration: deeply tied to the root `Makefile`, `cmake_unofficial`, test subdirectories, Emscripten, QEMU user-mode emulators, and GitHub-hosted runner images. It is the executable spec of supported compilers/architectures and feature combinations.
- Risks: comments already document flaky areas, especially AVX512 coverage and cppcheck non-fatal behavior. Matrix breadth is high, so maintenance cost and external runner-image churn are real risks.
- Study notes: read this alongside the `Makefile`; it reveals which targets are treated as release-critical and which macro combinations are expected to compile and run.
