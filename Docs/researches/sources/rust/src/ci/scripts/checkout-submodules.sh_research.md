# Research: sources/rust/src/ci/scripts/checkout-submodules.sh

## Purpose
This script checks out Rust repository submodules efficiently in CI, with support for shallow clones, skips, and beta-channel unshallowing.

## Important APIs/Data Structures
It reads `.gitmodules` paths and URLs into arrays, uses optional `SKIP_SUBMODULES`, and defines `fetch_github_commit_archive` for archive-based checkout of selected included submodules.

## Control Flow
It verifies it is at repository root, sources CI shared helpers, unshallows beta clones, computes submodule paths, filters skipped modules, then retries `git submodule deinit`, `sync`, and shallow recursive update.

## Dependencies
It depends on Git, curl, tar, `.gitmodules`, and `shared.sh` retry logic.

## Integration Points
CI setup invokes it before building so Rust submodules such as LLVM, Cargo, or tools are present unless explicitly skipped.

## Risks
Skipped submodules can break later jobs if assumptions change. The archive-based path is currently disabled by `included=""`, but stale code remains.

## Test/Build Signals
Signals are successful shallow submodule checkout and later build steps finding required submodule files.
