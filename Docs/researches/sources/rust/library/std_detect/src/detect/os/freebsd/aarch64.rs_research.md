# Research: sources/rust/library/std_detect/src/detect/os/freebsd/aarch64.rs

## Purpose
This file provides the FreeBSD AArch64 detector by reusing the generic AArch64 system-register detector.

## Important APIs/Data Structures
It publicly re-exports `super::super::aarch64::detect_features` within the crate.

## Control Flow
There is no local control flow; the FreeBSD module delegates all detection to the shared AArch64 `mrs` register reader and parser.

## Dependencies
It depends on the parent OS AArch64 module.

## Integration Points
`freebsd/mod.rs` selects this module on `target_arch = "aarch64"`, plugging generic AArch64 register parsing into the FreeBSD backend.

## Risks
The delegated detector assumes FreeBSD exposes the required system registers safely to userspace.

## Test/Build Signals
FreeBSD AArch64 builds confirm module wiring; runtime behavior depends on the shared detector.
