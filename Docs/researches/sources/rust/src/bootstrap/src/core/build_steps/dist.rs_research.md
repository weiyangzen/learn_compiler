# Research: sources/rust/src/bootstrap/src/core/build_steps/dist.rs

## Purpose

This file implements bootstrap distribution steps for Rust components. It prepares installer images and tarballs for rustc, standard libraries, documentation, tools, source bundles, LLVM support artifacts, codegen backends, GCC/libgccjit artifacts, combined extended installers, and platform-specific installers.

The file mostly packages artifacts produced elsewhere. It uses `Tarball` to stage files and delegates actual archive generation to the installer/tarball utilities. It also contains support helpers for Windows MinGW packaging, source filtering, LLVM runtime installation, and installer metadata.

## Important APIs/Data Structures

- `pkgname`, `distdir`, and `tmpdir` compute package names and distribution working paths.
- `Docs`, `JsonDocs`, and `RustcDocs` package HTML and JSON documentation outputs.
- `Mingw` packages MinGW/GNU Windows linker and runtime support. Helpers include `find_files`, `make_win_dist`, `make_win_llvm_dist`, `runtime_dll_dist`, and `get_cc_search_dirs`.
- `Rustc` packages the compiler component. Its nested `prepare_image` copies the compiler binary, rustdoc, rust-analyzer proc macro server, runtime libraries, LLVM runtime, LLD, rust-objcopy, wasm-component-ld, man pages, debugger scripts, target spec schema, copyright files, README, and license files.
- `DebuggerScripts` installs gdb/lldb/windbg support scripts into a compiler image.
- `Std` packages target standard-library artifacts using the `compile::Std` stamp and `copy_target_libs`.
- `RustcDev` packages rustc-private libraries plus a reduced compiler source tree.
- `Analysis` emits a deprecated `rust-analysis` component containing a removal notice.
- `Src`, `PlainSourceTarball`, and `PlainSourceTarballGpl` package source trees with different scopes and licensing constraints. `copy_src_dirs` and `prepare_source_tarball` implement filtered source copying and vendoring.
- Tool components include `Cargo`, `RustAnalyzer`, `Clippy`, `Miri`, `Rustfmt`, `LlvmTools`, `LlvmBitcodeLinker`, `Enzyme`, `Bootstrap`, and `BuildManifest`.
- Codegen backend components include `CraneliftCodegenBackend`, `GccCodegenBackend`, `GccDev`, and `Gcc`.
- `Extended` combines component tarballs and can produce macOS pkg and Windows MSI installers.
- LLVM helpers `install_llvm_file`, `maybe_install_llvm`, `maybe_install_llvm_target`, and `maybe_install_llvm_runtime` copy LLVM shared libraries and handle symlink/linker-script behavior.

## Control Flow

Most components follow the same `Step` pattern: `should_run` registers an alias, `is_default_step` decides whether it participates in default `x dist`, `make_run` builds the target-specific step value, and `run` ensures prerequisite build artifacts before adding files to a `Tarball`.

Documentation steps run or ensure doc generation, then package `builder.doc_out`, JSON std docs, or compiler docs into `share/doc/rust/...`.

`Rustc::run` creates a `rustc` tarball, calls `prepare_image`, adds MinGW runtime DLLs and third-party licenses when needed, and generates the tarball. `prepare_image` packages the assembled sysroot from `compile::Assemble`/`builder.sysroot`, plus runtime libraries, helper tools, debug scripts, target schema, man pages, and legal files.

`Std::run` skips non-build-host compilers, ensures the standard library was built, verifies UEFI rlib object format, copies target and self-contained artifacts from the build stamp into the tarball image, and emits a target-specific `rust-std` component.

`RustcDev::run` ensures compiler libraries, copies rustc-private artifacts from the librustc stamp, and includes a reduced source tree rooted at `lib/rustlib/rustc-src/rust`.

Source packaging uses `copy_src_dirs` to filter unwanted VCS metadata, generated files, irrelevant LLVM subprojects, large tests, and excluded subtrees. `Src` also vendors library workspace dependencies and writes a library cargo config, while `PlainSourceTarball` and `PlainSourceTarballGpl` create broader source tarballs for source-build consumers.

Tool distribution steps ensure their corresponding tool build step, add executables and completion/man/legal files where relevant, set preview overlays for preview tools, and generate tarballs only when configured by `extended` or tool lists.

`Extended::run` builds the core rustc and std tarballs first, optionally adds docs/tools/backend components, combines all generated tarballs into the top-level `rust` archive, and then conditionally builds macOS pkg or Windows MSI installers using platform tools and installer templates.

LLVM packaging paths first avoid system LLVM, then copy LLVM libraries from bootstrap-managed builds or CI LLVM. Shared-library symlinks are either preserved for CI LLVM-style internal tarballs or replaced with linker scripts for rustup-compatible components.

## Dependencies

This file depends on compile-step outputs and helpers: `compile::Std`, `compile::Rustc`, `compile::CraneliftCodegenBackend`, `compile::GccCodegenBackend`, `get_codegen_backend_file`, `normalize_codegen_backend_name`, and `libgccjit_path_relative_to_cg_dir`.

It depends on tool build steps for Cargo, rust-analyzer, Clippy, Miri, rustfmt, rustdoc-related helpers, rust-analyzer proc macro server, LLVM bitcode linker, and build-manifest. It depends on LLVM build steps for LLVM, LLD, Enzyme, and shared-library placement.

Other internal dependencies include `Vendor`, documentation formats, GCC target-pair logic, `Tarball`, `GeneratedTarball`, `OverlayKind`, build stamps, channel metadata, installer command execution, helper path utilities, and `object` archive parsing for UEFI validation.

External tool dependencies include C compiler search-dir output, `pkgbuild` and `productbuild` on macOS, WiX `heat.exe`, `candle.exe`, and `light.exe` for Windows MSI generation, and filesystem support for symlinks or linker-script replacements depending on component type.

## Integration Points

Distribution steps are invoked through bootstrap aliases such as `rustc`, `rust-std`, `rust-docs`, `rust-src`, `cargo`, `clippy`, `rustfmt`, `llvm-tools`, `extended`, `gcc`, and others. `StepMetadata::dist` records component names, targets, and build compilers for orchestration and reporting.

The file integrates tightly with sysroot layout. It expects compile steps to place artifacts under `bin`, `lib`, `lib/rustlib/<target>/lib`, `lib/rustlib/<target>/bin`, `codegen-backends`, and self-contained subdirectories. It mirrors those layouts into tarball images.

It integrates with rustup/installer overlay conventions through `Tarball::set_overlay`, `is_preview`, `include_target_in_component_name`, `permit_symlinks`, and `combine`. Component naming and ordering in `Extended` matter for upgrade/uninstall behavior, especially rustc before rust-std.

It also feeds `download-rustc`, `download-ci-llvm`, and `download-ci-gcc` workflows by producing internal tarballs such as `rustc-dev`, `rust-dev`, `gcc-dev`, `bootstrap`, `build-manifest`, and reproducible artifact packages.

## Risks

Packaging logic assumes stable sysroot and stamp layouts from `compile.rs`. Changes in where compile steps place rustc, std, codegen backends, LLVM tools, or self-contained runtime files must be mirrored here.

Windows packaging is sensitive to external GCC search paths, MinGW/GNU LLVM file names, runtime DLL availability, and WiX environment setup. Missing `WIX`, incomplete search dirs, or changed import-library sets cause installer failures.

macOS packaging shells out to platform packaging tools and rewrites installer templates based on built tools. Missing tools or stale template filters can produce incomplete installers.

Source filtering is deliberately opinionated and can accidentally omit files needed by downstream source builds or include large/unwanted paths. LLVM subproject filtering and GPL/non-GPL source separation are especially sensitive.

LLVM symlink handling differs by destination. Replacing symlinks with linker scripts is rustup-compatible, but wrong handling could break dynamic linking for tools using rustc-private libraries. System LLVM is intentionally not copied, which assumes runtime loader paths are handled externally.

Preview and unstable tools are gated by configuration and channel checks. Incorrect `is_default_step` or unstable-feature gating could publish unsupported components or omit expected preview tools.

`Extended` manually enumerates components and installer fragments. Adding a component elsewhere does not automatically include it in combined archives, macOS pkg generation, or Windows MSI generation.

## Test/Build Signals

Useful validation signals are successful `x dist rustc`, `x dist rust-std`, `x dist rust-docs`, `x dist rust-src`, and `x dist extended` for representative host targets. Tool-specific checks include `x dist cargo`, `x dist clippy`, `x dist rustfmt`, `x dist rust-analyzer`, `x dist llvm-tools`, and codegen backend dist steps when enabled.

Artifact signals include generated tarballs under the dist directory, correct target-qualified component names, expected overlay names, populated `share/doc` legal files, correct `lib/rustlib/<target>` contents, and valid combined tarball contents.

Platform-specific signals include MinGW runtime/linker files in Windows GNU components, successful WiX MSI creation when `WIX` is set, successful macOS pkg creation on Apple hosts, and correct LLVM shared-library placement for dynamic LLVM builds.

Safety signals include `verify_uefi_rlib_format` passing for UEFI targets, source tarballs containing required version and git metadata files, vendored cargo configs appearing when requested, and skipped components returning `None` rather than failing when disabled or unsupported.
