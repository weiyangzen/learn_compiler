# Research: sources/rust/src/ci/scripts/install-ninja.sh

## Purpose
This script installs Ninja on Windows and macOS CI hosts and enables Ninja in Rust configure arguments.

## Important APIs/Data Structures
On Windows it downloads `2024-03-28-v1.11.1-ninja-win.zip` from Rust CI mirrors and updates `RUST_CONFIGURE_ARGS` with `--enable-ninja`.

## Control Flow
For Windows, it creates a `ninja` directory, downloads and extracts the zip with 7z, removes the archive, sets the configure env, and adds the directory to PATH. For macOS, it installs Ninja through Homebrew.

## Dependencies
It depends on shared platform helpers, curl, 7z on Windows, Homebrew on macOS, and GitHub environment command files.

## Integration Points
LLVM and Rust native builds can use Ninja when configured, reducing build time on host CI.

## Risks
Windows mirror archive path and extraction behavior are fixed. Homebrew install can be slow or flaky on macOS.

## Test/Build Signals
Signals are `ninja` available on PATH and bootstrap configure accepting `--enable-ninja`.
