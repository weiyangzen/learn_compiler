# Research: sources/rustc_codegen_gcc/build_system/src/prepare.rs

## Purpose
The `prepare` command creates local inputs needed by the backend test suite: patched sysroot sources, cloned benchmark/test repositories, and installed helper tools.

## Important APIs/Data Structures
`PrepareArg` captures `--cross`, `--only-libcore`, `--libgccjit12-patches`, and `--sysroot-source`. `prepare_libcore` copies rust source `library/` into `build/build_sysroot/sysroot_src`, initializes a git repository, and applies ordered patch sets. `clone_and_setup` clones repositories under `build/`, checks out pinned commits, and runs optional setup callbacks. `build_raytracer` and `prepare_rand` provide repository-specific setup.

## Control Flow
`run()` parses arguments, computes the sysroot directory, and always calls `prepare_libcore`. Unless `--only-libcore` is set, it installs `hyperfine`, clones pinned `rand`, `regex`, and `simple-raytracer` repositories, builds the raytracer LLVM baseline, and applies the rand warning patch. Patch application is committed after each patch to keep the generated source tree auditable.

## Dependencies
The file depends on `rustc_info::get_rustc_path`, utility functions for cargo install, cloning, directory creation, file removal, commands, and walking patch directories. It requires `rust-src`, `git`, `cp`, `mv`, `cargo`, and the configured patch directories.

## Integration Points
`test.rs` later consumes the prepared sysroot and cloned repositories for libcore, rand, regex, and raytracer tests. `build.rs` likely consumes `build/build_sysroot/sysroot_src` when compiling the sysroot.

## Risks
The command mutates cloned repositories with `git checkout -- .`, checkout to fixed commits, and patch commits; local edits under `build/` are discarded. Patch collection order is lexical after merging optional directories, so naming controls patch sequencing. Missing `rust-src` or a custom sysroot without `library/` fails early.

## Test/Build Signals
Success prints `Successfully prepared libcore for building` and `Successfully ran prepare`. Failures commonly come from missing `rust-src`, patch conflicts, clone failures, unavailable external commands, or repository layout changes at pinned commits.
