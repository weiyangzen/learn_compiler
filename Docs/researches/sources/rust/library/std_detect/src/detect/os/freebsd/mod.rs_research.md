# Research: sources/rust/library/std_detect/src/detect/os/freebsd/mod.rs

## Purpose
This module selects the correct FreeBSD runtime feature detector for the active architecture.

## Important APIs/Data Structures
It declares `mod auxvec` and uses `cfg_select!` to choose AArch64, ARM, PowerPC64, or a default empty detector.

## Control Flow
At compile time, the active architecture branch imports the relevant submodule and re-exports its `detect_features`. Unsupported FreeBSD architectures return `cache::Initializer::default()`.

## Dependencies
It depends on FreeBSD submodules and `cache` for the fallback branch.

## Integration Points
`detect/mod.rs` selects this module on `target_os = "freebsd"`.

## Risks
Wrong cfg routing would either omit detection or compile an incompatible detector for the target.

## Test/Build Signals
FreeBSD cross-target builds validate branch selection.
