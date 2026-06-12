# Research: sources/rust/src/bootstrap/src/core/build_steps/llvm.rs

## Purpose
This file owns native LLVM-family builds in bootstrap: LLVM itself, OpenMP/offload runtimes, Enzyme, LLD, sanitizer runtimes, musl CRT objects, and libunwind. It also detects reusable LLVM installations or CI artifacts and centralizes CMake configuration for native projects.

## Important APIs/Data Structures
- `LlvmResult` exposes the host `llvm-config` and target LLVM CMake directory.
- `LlvmBuildStatus` and `Meta` model already-built/downloaded LLVM versus a required source build.
- `prebuilt_llvm_config` handles custom `llvm-config`, CI LLVM, submodule updates, smart stamps, and output paths.
- `LLVM_INVALIDATION_PATHS`, `detect_llvm_freshness`, and `is_ci_llvm_available_for_target` govern CI artifact reuse.
- `CcFlags`, `LdFlags`, `configure_cmake`, and `configure_llvm` are shared CMake setup helpers.
- Step outputs include `BuiltOmpOffload`, `BuiltEnzyme`, `PathBuf` outputs for LLD/CRT/libunwind, and `SanitizerRuntime` metadata.

## Control Flow
`Llvm::run` normalizes target triples, asks `prebuilt_llvm_config` whether a build is needed, rejects unsupported shared LLVM on most Windows targets, prepares CMake definitions for targets, assertions, projects, runtimes, PGO, zlib/zstd, plugins, cross compilation, version suffixes, link flags, and compiler tools, then runs CMake and writes the LLVM stamp. Cross LLVM builds first ensure host LLVM for tablegen tools. Post-build code creates Darwin shared-library symlinks and strips Linux shared LLVM debuginfo when appropriate.

`OmpOffload`, `Enzyme`, `Lld`, `Sanitizers`, `CrtBeginEnd`, and `Libunwind` are separate steps that ensure LLVM or LLVM submodules as needed, compute their own output directories and stamps, configure CMake or `cc::Build`, and return artifact paths. Sanitizers enumerate supported runtimes by target triple. CRT and libunwind use source freshness checks or direct object compilation rather than the main LLVM CMake tree.

## Dependencies
The file depends on CMake, `cc`, bootstrap builders and target config, `BuildStamp`, smart stamp hashing, Git freshness, command helpers, compiler/linker discovery, LLVM/GCC-like toolchain configuration, `src/llvm-project`, `src/tools/enzyme`, optional external Clang, and platform-specific helper functions such as `libdir`, `exe`, and `get_clang_cl_resource_dir`.

## Integration Points
`Llvm` is triggered by `src/llvm-project` and feeds compiler builds through `llvm-config` and CMake metadata. LLD output is later copied as Rust's linker support. Sanitizer runtime names are used by rustc distribution/runtime packaging. CI download invalidation is tied to LLVM source, download stamp, and `src/version`. Configuration comes from many `bootstrap.toml` fields such as LLVM assertions, targets, clang, polly, ThinLTO, shared linking, zstd, ccache, static libstdc++, link jobs, and custom build config.

## Risks
LLVM builds are highly platform-sensitive: CMake system names, Apple architecture/sysroot settings, MSVC generator behavior, jobserver handling, atomic libraries, static libstdc++, rpaths, and shared-library version suffixes can all break builds or distribution artifacts. Stamp hashes must include submodule state and relevant config-like invalidation inputs, or stale native artifacts can be reused. Optional external Clang for offload and Enzyme's LLVM-versioned library names create additional rebuild and compatibility risks.

## Test/Build Signals
Signals include `x build src/llvm-project`, `x build src/llvm-project/lld`, `x build sanitizers`, targets needing crtbegin/crtend or libunwind, and compiler builds that consume LLVM. `llvm-config --version` must report LLVM major >= 21 for custom LLVM. Stamp files under native output directories, CMake configure/build failures, missing expected dylibs, and sanitizer runtime target failures are the main validation signals.
