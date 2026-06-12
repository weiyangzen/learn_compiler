# Research: sources/rust/src/bootstrap/src/core/build_steps/gcc.rs

## Purpose
This file builds, downloads, or locates `libgccjit.so` for the GCC codegen backend. It keeps GCC native build artifacts cached because building GCC is expensive and cannot be handled efficiently inside ordinary Cargo build scripts.

## Important APIs/Data Structures
- `GccTargetPair { host, target }` identifies the machine that executes `libgccjit` and the target for generated assembly.
- `Gcc` is the bootstrap `Step`; its output is `GccOutput`.
- `GccOutput::libgccjit()` exposes the selected library path.
- `GccBuildStatus` distinguishes `AlreadyBuilt(PathBuf)` from `ShouldBuild(Meta)`.
- `Meta` carries stamp, output, install, and source root paths.
- `add_cg_gcc_cargo_flags` injects the built lib directory into Cargo rustflags.

## Control Flow
`Gcc::make_run` schedules a native host-target pair by default. `run` calls `get_gcc_build_status`; if a library already exists or was downloaded from CI, it returns immediately. Otherwise it removes the old stamp, builds GCC, writes the stamp, and returns the expected `libgccjit.so` path. Status detection first checks an externally configured `libgccjit_libs_dir`, then attempts CI download for supported native Linux configurations, then computes a smart stamp from `src/gcc` and the in-tree GCC SHA. If rebuild is needed, `build_gcc` copies the GCC source tree into the build output, runs `contrib/download_prerequisites`, configures GCC for `c,jit,lto`, and runs `make` plus `make install`.

## Dependencies
The file depends on bootstrap builder and Cargo types, target selection, `BuildStamp`, `generate_smart_stamp_hash`, command helpers, Git freshness helpers for CI downloads, configured C/C++ tools, optional ccache, and the `src/gcc` submodule.

## Integration Points
The step is triggered by `src/gcc` or alias `gcc`. Codegen backend build steps call `Gcc` and then use `add_cg_gcc_cargo_flags` so Rust code can link against `libgccjit`. CI artifact lookup uses `gcc_ci_mode`, `download_ci_gcc`, `src/bootstrap/download-ci-gcc-stamp`, and the build output's `ci-gcc` root.

## Risks
Cross `libgccjit` download/build is explicitly unsupported when the externally provided directory lacks a matching host/target library. CI download is only implemented for native `x86_64-unknown-linux-gnu`. Building GCC with Clang is rejected because it is known to misbehave. The source tree is copied before building to avoid modifying read-only mounted sources, so copy/link behavior and stamp correctness matter for incremental rebuilds.

## Test/Build Signals
Useful signals are `x build gcc`, codegen-gcc builds that consume `libgccjit`, CI download logs, and stamp behavior in `build/<host>/gcc/<target>`. Failures surface from missing external libraries, unsupported cross configuration, GCC configure/make failures, or a missing installed `lib/libgccjit.so`.
