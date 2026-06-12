# Research: sources/rust/compiler/rustc_codegen_cranelift/build_system/prepare.rs

## Purpose

`prepare.rs` fetches pinned external repositories, verifies content hashes, copies sources into build directories, initializes temporary git repositories, and applies local patch series.

## Important APIs/Data Structures

Important APIs/data structures are `prepare`, `GitRepo`, `GitRepoUrl`, `GitRepo::github`, `fetch`, `patch`, `source_dir`, `apply_patches`, `hash_file`, `hash_dir`, `clone_repo`, `init_git_repo`, `get_patches`, and `git_command`.

## Control Flow

`prepare` creates the download directory and fetches test repositories. `GitRepo::fetch` reuses downloads with matching hashes, otherwise clones a pinned revision, removes `.git`, installs a lockfile if present, and verifies the content hash. `patch` verifies then calls `apply_patches`, which copies source, initializes a git repo, and applies sorted `patches/*-<crate>*.patch` files via `git am`.

## Dependencies

Dependencies include git, filesystem copy/delete operations, `Dirs`, `RelPath`, utility functions, pinned external repository revisions and hashes, local patch and lock files, and process execution.

## Integration Points

The module integrates with `prepare` command, tests for rand/regex/portable-simd/sysroot tests, stdlib patching in `build_sysroot.rs`, ABI Cafe, and benchmark repository setup.

## Risks

Risks include non-cryptographic content hashes, repository availability, patch ordering by filename, current patch naming conventions, destructive clearing of target dirs, and reliance on git user config overrides. Hash mismatches force re-prepare and can block tests.

## Test/Build Signals

Signals are `[FRESH]`, `[CLONE]`, `[COPY]`, and `[PATCH]` logs, successful `./y.sh prepare`, hash verification success, and downstream cargo builds from patched sources.
