# Research: sources/rust/src/bootstrap/src/core/build_steps/compile.rs

## Purpose

This file implements the core bootstrap compilation pipeline for the Rust standard library, rustc, codegen backends, startup/runtime objects, sysroot creation, and final compiler assembly. It is where bootstrap translates high-level build steps into Cargo invocations, native runtime copies, artifact stamps, and sysroot layout.

The file also provides shared helper APIs used by other build steps. In particular, Clippy and other check-like steps reuse `std_cargo`, `rustc_cargo`, `run_cargo`, artifact keep modes, and stamp conventions from this file.

## Important APIs/Data Structures

- `Std` builds the standard library for a target with a given build compiler. It tracks selected crates, `force_recompile`, extra rust flags, and a MIR-opt-test mode.
- `StdLink` copies already-built standard-library artifacts into a target compiler sysroot.
- `StartupObjects` builds Windows GNU startup objects such as `rsbegin.o` and `rsend.o`.
- `Rustc` builds compiler crates for a host target using a previous-stage build compiler. It returns `BuiltRustc`, which records the compiler that actually produced artifacts, including uplift cases.
- `rustc_cargo` and `rustc_cargo_env` configure Cargo and build-script environment for compiler builds, including rustc feature selection, LLVM settings, release metadata, LTO/PGO flags, linker behavior, jemalloc settings, and ccache.
- `RustcLink` copies rustc-private rlibs/rmetas into the appropriate sysroot for tools that link against compiler internals.
- `GccDylibSet`, `GccCodegenBackendOutput`, `GccCodegenBackend`, and `CraneliftCodegenBackend` build and install optional codegen backends.
- `Sysroot` computes and initializes a compiler sysroot directory, handling stage0, downloaded CI rustc, test sysroots, and source symlinks.
- `Assemble` creates a usable compiler sysroot, ensuring previous-stage compilers, rustc libraries, codegen backends, LLD, LLVM runtime files, helper tools, and the final `rustc` executable are installed.
- `ArtifactKeepMode` controls which Cargo-produced artifacts are written into a build stamp: only rlibs, only rmetas, both, or custom filename logic.
- `run_cargo` and `stream_cargo` execute Cargo with JSON output, collect relevant artifacts, write dependency-type-tagged stamp contents, and return artifact paths.

## Control Flow

`Std::run` first handles reuse cases: stage0 normally links existing std, `download-rustc` can copy CI std contents for host targets, and `keep-stage` can reuse old libstd artifacts. If building is required, it ensures `StartupObjects`, copies third-party and self-contained runtime objects, configures cargo with `std_cargo`, sets synthetic-target and extra flags, runs Cargo through `run_cargo`, and then ensures `StdLink`.

`std_cargo` configures the library build. It sets Apple deployment target variables, profiler and compiler-rt paths, package selections, no-std versus sysroot manifest paths, feature strings, native library search paths for musl/WASI, LTO behavior, RISC-V unwind tables, and doc root crate attributes.

`Rustc::run` starts by honoring `download-rustc`, then ensures std for the target that the built rustc will link to. It may reuse old artifacts with `keep-stage` or uplift stage2 rustc artifacts to later stages when full bootstrap is disabled. For a real build, it also ensures host std for build scripts/proc macros, creates a `Mode::Rustc` cargo command with `rustc_cargo`, applies selected package filters, sets BOLT flags when configured, runs cargo with a custom keep filter, optionally strips debug info, and ensures `RustcLink`.

`Assemble::run` is the final sysroot assembly path. Stage0 returns immediately after basic validation. Non-stage0 builds install LLVM tools and self-contained helper binaries when enabled, handle `download-rustc` reuse, recursively ensure the previous-stage build compiler, build or uplift rustc artifacts, copy runtime dylibs and proc-macro-aware files, install requested codegen backends and libgccjit dylibs, install LLD or wasm component linker artifacts, install LLVM runtime and target libraries, and copy the built `rustc-main` binary into `bin/rustc`.

`run_cargo` is the artifact collection core. It computes target and host output directories from the stamp path, streams Cargo JSON messages, filters compiler artifacts according to `ArtifactKeepMode`, classifies artifacts as host, target, or target self-contained dependencies, resolves top-level un-hashed artifacts to hashed `deps` files by size and modification time, appends additional native dependencies, sorts entries, and writes the stamp file with compact dependency-type prefixes.

## Dependencies

This file depends heavily on bootstrap infrastructure: `Builder`, `Cargo`, `Step`, `RunConfig`, `ShouldRun`, `StepMetadata`, `Compiler`, `Mode`, `Kind`, `TargetSelection`, `DependencyType`, `FileType`, and build stamps. It uses configuration types such as `CompilerBuiltins`, `DebuginfoLevel`, `LlvmLibunwind`, `RustcLto`, and `DefaultLinuxLinkerOverride`.

It integrates with neighboring build-step modules `gcc`, `tool`, `dist`, and `llvm`. LLVM dependencies cover libunwind, CRT begin/end objects, sanitizer runtimes, LLVM itself, offload, Enzyme, and codegen backend support. Tool dependencies cover `RustcPrivateCompilers`, LLD wrapper artifacts, and the LLVM bitcode linker.

External command dependencies include rustc, Cargo, C/C++ compilers queried via `-print-file-name`, `install_name_tool`, `codesign`, `strip`, and `llvm-config`-derived tools. Serialization dependencies include `serde_derive::Deserialize` and `serde_json` parsing of Cargo message JSON.

## Integration Points

Other bootstrap steps call `builder.std`, `builder.ensure(Rustc::new(...))`, `builder.ensure(Assemble { ... })`, and helpers like `std_cargo`, `rustc_cargo`, `rustc_cargo_env`, `run_cargo`, `strip_debug`, `get_codegen_backend_file`, and `normalize_codegen_backend_name`.

Distribution code reads build stamps generated here to package std, rustc-dev, and codegen backends. Clippy and check-oriented steps reuse cargo configuration and artifact-retention behavior. Sysroot assembly calls into `dist::maybe_install_llvm_target` and `dist::maybe_install_llvm_runtime`, so compile and dist are mutually integrated around LLVM runtime placement.

The file is also the bridge between Cargo artifacts and rustc sysroot semantics. `add_to_sysroot` consumes stamp files and copies artifacts into `lib/rustlib/<target>/lib`, host libdirs, and `self-contained` directories while checking for duplicate rustc-private crate versions.

## Risks

Stage reuse and uplift logic is subtle. `download-rustc`, `keep-stage`, `force_recompile`, stage1 std uplift, and stage2 rustc uplift all change which compiler actually produced artifacts. Callers must use returned stamps or `BuiltRustc` data rather than assuming the requested compiler built the files.

Sysroot deletion in `Sysroot::run` avoids caching bugs but increases the importance of step ordering. Missing a required copy or symlink can leave a freshly recreated sysroot incomplete.

`run_cargo` artifact discovery depends on Cargo JSON output, target directory conventions, file sizes, and mtimes to map top-level artifacts back to hashed files. Changes in Cargo output shape or artifact placement can break stamp generation.

Native runtime copying is target-specific and error-prone. Musl, WASI, Windows GNU/GNU LLVM, sanitizer runtimes, LLVM libunwind, UEFI object format, and Apple signing/install-name handling all have distinct conditions.

LLVM environment setup intentionally skips expensive LLVM builds during some check builds. This reduces rebuild cost but risks environment drift between check and build if the skip heuristics become stale.

Codegen backend handling is complex for GCC because libgccjit is target-pair-specific. The current assembly installs a maximal set of dylibs for hosts and std targets, which is correct but potentially expensive.

## Test/Build Signals

Strong validation signals include successful `x build library`, `x build compiler`, `x build rustc`, and multi-stage builds with and without `download-rustc`, `keep-stage`, and `full-bootstrap`. Cross-target std builds exercise native runtime copying and sysroot target libdirs.

Artifact-level signals are correct build stamp contents, absence of duplicate `rustc_*` crate errors in `add_to_sysroot`, correctly populated `stageN` or `ci-rustc-sysroot` directories, and a runnable assembled `bin/rustc`.

Target-specific signals include successful Windows GNU startup object handling, musl/WASI self-contained artifacts, sanitizer runtime copies and Apple signing, LLVM shared-library placement, codegen backend dylib stamps, and UEFI rlib format validation from distribution steps.

Cargo failure propagates through `stream_cargo` and `run_cargo`, which exit on unsuccessful status. Debug stripping should leave file mtimes preserved to avoid unnecessary rebuilds on the next bootstrap invocation.
