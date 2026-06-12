# Research: sources/rust/src/ci/scripts/install-clang.sh

## Purpose
This script installs a pinned Clang for Windows MSVC CI builders and removes an unwanted preinstalled LLVM tree.

## Important APIs/Data Structures
`LLVM_VERSION=20.1.3` selects mirrored Windows installers. It uses GitHub environment commands `ciCommandAddPath` and `ciCommandSetEnv`.

## Control Flow
For Windows non-MinGW jobs, it creates `citools/clang-rust`, selects `woa64` for AArch64 jobs or `win64` otherwise, downloads the mirrored LLVM installer, extracts it with 7z, sets `llvm.clang-cl` in `RUST_CONFIGURE_ARGS`, disables CI LLVM downloading, and removes `/c/Program Files/LLVM`.

## Dependencies
It depends on Windows/MSYS shell, 7z, curl, Rust CI mirrors, and shared CI command helpers.

## Integration Points
MSVC dist and test builders use this Clang as `clang-cl` for LLVM/rustc compilation and to satisfy native dependency requirements such as Ring on Arm64.

## Risks
LLVM version comments note synchronization with Docker `build-clang.sh`. Incorrect path conversion or installer layout changes can break configuration.

## Test/Build Signals
Signals are PATH/env updates in GitHub Actions and successful Windows MSVC builds using the configured `clang-cl`.
