# Research: sources/rust/compiler/rustc_codegen_gcc/build_system/src/prepare.rs

## Purpose

`prepare.rs` prepares local dependencies needed to build and test `rustc_codegen_gcc`. It copies Rust source for the build sysroot, initializes it as a git repository, applies patches, installs helper tools, clones external test projects, and patches `rand`.

## Important APIs and Data Structures

- `run()` is the subcommand entry point.
- `PrepareArg` stores `--cross`, `--only-libcore`, `--libgccjit12-patches`, and `--sysroot-source`.
- `prepare_libcore()` copies `library/` into `build/build_sysroot/sysroot_src`, initializes git, and applies patch sets.
- `clone_and_setup()` clones a repository, checks out a fixed commit, and optionally runs a setup callback.
- `build_raytracer()` builds the simple raytracer with the default backend for performance comparison.

## Control Flow

Argument parsing first decides whether help was requested. `run()` resolves the sysroot directory and calls `prepare_libcore()`. That function either canonicalizes a custom sysroot source or finds `rust-src` via the active rustc, removes any existing copied sysroot source, copies the library tree, commits it, gathers applicable patches, and applies each patch as a separate commit. Unless `--only-libcore` is set, `run()` installs `hyperfine`, clones pinned `rand`, `regex`, and `simple-raytracer` repositories, runs the raytracer setup callback, and applies a local patch to `rand`.

## Dependencies

The module depends on `get_rustc_path`, `get_sysroot_dir`, git helpers, command wrappers, `cargo_install`, directory walking, and filesystem helpers from `utils`. It also relies on system `cp`, `git`, `cargo`, patch files under `patches/`, `rust-src`, and network access for cloning external repositories.

## Integration Points

The `prepare` command feeds the build sysroot consumed by build and test commands. The fixed external repositories are later used by extended test runners. The `GIT_CMD` constant gives temporary git identity settings so preparation works on machines without global git user configuration.

## Risks

Preparation deletes and recreates `build/build_sysroot/sysroot_src`, so local edits there are lost. Patch application is order-sensitive and uses lexicographic sorting. Pinned external commits may disappear only in unusual repository history events, but clone/network failures are common operational risks. `prepare_rand()` assumes `build/rand` exists and has the expected patch context.

## Test and Build Signals

Signals include successful `build_system prepare --only-libcore`, git commits in the copied sysroot source, successful patch application, cloned external repositories at their pinned commits, and later sysroot/test builds using the prepared tree.
