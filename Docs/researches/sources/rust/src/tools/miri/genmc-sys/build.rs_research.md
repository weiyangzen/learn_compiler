# Research: sources/rust/src/tools/miri/genmc-sys/build.rs

## Purpose
This build script acquires a pinned GenMC source tree, builds the GenMC model-checker library, compiles Miri's C++ shim through `cxx_build`, and emits Rust link/rebuild directives.

## Important APIs/Data Structures
Important constants are `GENMC_DOWNLOAD_PATH`, `GENMC_MODEL_CHECKER`, `RUST_CXX_BRIDGE_FILE_PATH`, and `GENMC_CMAKE_PROFILE`. The nested `downloading` module defines `GENMC_GITHUB_URL`, `GENMC_COMMIT`, and helpers for repository validation, fetch, clone, and checkout.

## Control Flow
`main` returns immediately for feature `check_only`. Otherwise it chooses `GENMC_SRC_PATH` if provided or downloads/checks out the pinned commit, then calls `compile_cpp_dependencies`. That function builds GenMC with CMake in a dedicated out dir, emits `rustc-link-search`/`rustc-link-lib`, compiles `MiriInterface/Exploration.cpp` and `Setup.cpp` through the CXX bridge, and emits rebuild directives.

## Dependencies
It depends on `git2` for clone/fetch/status, `cmake` for GenMC, `cxx-build` for bridge generation, and a C++23 compiler. It also relies on GenMC's CMake install layout containing `lib/genmc` and `include`.

## Integration Points
The script builds the native side for `genmc-sys`, which is consumed by Miri's optional GenMC feature. It reads the bridge definition from `src/lib.rs` and C++ headers/sources under `cpp`.

## Risks
Network fetch and local checkout state are high-risk. The script refuses modified downloaded repos to avoid data loss, but this can block builds. `option_env!("GENMC_SRC_PATH")` captures the variable at compile time, so environment handling must be deliberate. Native compiler/CMake failures surface during Cargo build.

## Test/Build Signals
`cargo build -p genmc-sys --features check_only` should type-check without native work. A full GenMC build should emit static link directives for `genmc_lib` and `genmc_interop`.
