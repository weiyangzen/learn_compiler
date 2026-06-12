# Research: sources/rust/bootstrap.example.toml

## Purpose
`bootstrap.example.toml` is the commented reference configuration for Rust's bootstrap build. It documents defaults and supported knobs for LLVM, GCC, build stages, documentation, tools, compiler flags, distribution artifacts, and target-specific settings.

## Important APIs/Data Structures
The file uses TOML sections and dotted keys such as `llvm.download-ci-llvm`, `build.host`, `rust.optimize`, `dist.compression-formats`, and `[target.x86_64-unknown-linux-gnu]`. Most entries are commented out with default values or expressions, making the file both a template and a source of user-facing build documentation.

## Control Flow
Bootstrap loads `bootstrap.toml` by default, while this example describes the values users may copy into that file or pass through a custom `--config`. The file starts with global inheritance and change tracking, then proceeds through LLVM/GCC setup, general build/install configuration, Rust compilation options, distribution options, and per-target overrides. Comments also describe precedence, such as target-specific options overriding global settings and included config files overriding one another right-to-left.

## Dependencies
The options reference `x.py`, `./configure`, Cargo, rustc, rustdoc, rustfmt, cargo-clippy, GDB, LLDB, node, yarn, Python, Windows resource compiler, REUSE, LLVM CMake/Ninja tooling, GCC/libgccjit, Android NDK, QEMU root filesystems, and platform linkers/archivers.

## Integration Points
This file is consumed indirectly by developers and by bootstrap's configuration parser when copied or extended. It also documents interactions with CI-downloaded LLVM/rustc/GCC artifacts, source tarballs, vendored dependencies, compiler stage selection, codegen backend selection, and target sysroots.

## Risks
Incorrect settings can change crate IDs, symbol mangling, ABI compatibility, PGO reuse, incremental caches, linker selection, or available LLVM targets. The comments call out unsupported or high-risk combinations such as unoptimized compiler builds, disabled LLVM assertions, mismatched clippy/rustc toolchains, and target-specific split debuginfo behavior.

## Test/Build Signals
The signals are bootstrap outcomes: `x.py build`, `x.py check`, `x.py test`, `x.py doc`, `x.py dist`, and target-specific compiletest runs. The `change-id` mechanism warns when major config defaults change, while options such as `build.print-step-timings`, `build.metrics`, and `build.tidy-extra-checks` affect diagnostics and validation visibility.
