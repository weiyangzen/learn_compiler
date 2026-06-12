# Research: sources/rust/library/std_detect/src/detect/os/linux/auxvec/tests.rs

## Purpose
This file tests Linux auxv reading from libc, `/proc/self/auxv`, and embedded fixture bytes.

## Important APIs/Data Structures
It uses `auxv`, `getauxval`, `auxv_from_file`, and `auxv_from_file_bytes`. Architecture-specific fixture tests check ARM and AArch64 auxv samples.

## Control Flow
Tests compare runtime auxv values with direct `getauxval` where supported, dump auxv values for diagnostics, parse fixture bytes, and compare `/proc/self/auxv` parsing with the main `auxv` function.

## Dependencies
It depends on Linux auxv parser internals, target cfgs, and fixture files under `src/detect/test_data`.

## Integration Points
The module is included by `linux/auxvec.rs` under `#[cfg(test)]`.

## Risks
Some targets under QEMU have incomplete HWCAP reporting, so the direct comparison test excludes MIPS/MIPS64. Procfs availability can vary.

## Test/Build Signals
Passing tests signal that getauxval and procfs paths agree and fixture parsing handles missing HWCAP2 correctly.
