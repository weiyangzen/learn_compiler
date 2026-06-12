# Research: sources/rust/src/ci/scripts/install-mingw.sh

## Purpose
This script installs vendored MinGW or llvm-mingw toolchains for Windows GNU CI builders.

## Important APIs/Data Structures
It pins 32-bit and 64-bit GCC MinGW `.7z` archives plus AArch64 and x86_64 llvm-mingw `.zip` archives. It selects `mingw_dir`, `mingw_archive`, and sometimes `arch` based on `CI_JOB_NAME`.

## Control Flow
For Windows MinGW jobs, it classifies architecture/flavor, adds MSYS2 usr/bin to PATH, downloads and extracts the selected archive, normalizes llvm-mingw directory names and config symlink, adds the toolchain bin directory to PATH, and initializes MSYS2 except on AArch64 llvm jobs.

## Dependencies
It depends on Windows/MSYS, curl, 7z, unzip, cygpath, rustup for AArch64 gnullvm default selection, and Rust CI mirrors.

## Integration Points
`jobs.yml` MinGW and llvm-mingw jobs rely on this setup before invoking Rust bootstrap and tests.

## Risks
Job-name pattern matching drives behavior; new job names need updates. Archive layout changes can break extraction or symlink fixes.

## Test/Build Signals
Signals are PATH updates, successful toolchain extraction, and Rust GNU Windows builds locating target compilers.
