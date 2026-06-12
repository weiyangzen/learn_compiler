# Research: sources/rust/compiler/rustc_codegen_cranelift/build_system/build_sysroot.rs

## Purpose

`build_sysroot.rs` constructs the `dist` sysroot layout used by `rustc-clif`, including wrapper binaries and either no libraries, LLVM-provided libraries, or a Cranelift-built standard library.

## Important APIs/Data Structures

Important APIs/data structures are `build_sysroot(...) -> Compiler`, `SysrootTarget { triple, libs }`, `SysrootTarget::install_into_sysroot`, `build_sysroot_for_triple`, `build_llvm_sysroot_for_triple`, `build_clif_sysroot_for_triple`, `STDLIB_SRC`, and `STANDARD_LIBRARY`.

## Control Flow

`build_sysroot` clears `dist`, copies or names the backend, compiles wrapper scripts into `dist` and `dist/bin`, builds host libraries, optionally builds target libraries for cross-compilation, installs libraries into `lib/rustlib/<triple>/lib`, and returns a `Compiler` configured to use the wrappers. The Cranelift path copies and patches rust-src, configures rustflags, builds the std sysroot package in release mode, and collects produced libraries from cargo build output directories.

## Dependencies

Dependencies include rust-src in the default sysroot, `apply_patches`, `get_default_sysroot`, `get_file_name`, `CargoProject`, `Compiler`, hard-link helpers, `config::get_bool("keep_sysroot")`, wrapper source files, environment remapping variables, and target-specific linker/runner setup.

## Integration Points

It is the main integration point between the built backend, wrapper scripts, sysroot tests, ABI Cafe, benchmarks, and cross-target execution. The returned `Compiler` is passed to tests and benchmark code.

## Risks

Risks are high because the code mutates `dist` and build directories, assumes cargo's build-output layout, filters LLVM sysroot libraries by filename, relies on nightly `-Z` flags, and must keep wrapper compile-time environment in sync with runtime layout. Cross targets require host tools such as qemu, wine, and target linkers.

## Test/Build Signals

Build signals are successful `./y.sh build` for `none`, `llvm`, and `clif` sysroot modes, wrapper binaries under `dist/bin`, libraries under `dist/lib/rustlib`, and downstream example/test execution with the returned compiler.
