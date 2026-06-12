# Research: sources/rust/library/std_detect/src/detect/os/linux/aarch64/tests.rs

## Purpose
This file tests Linux AArch64 auxv parsing for HWCAP and HWCAP2 fixture data.

## Important APIs/Data Structures
It uses `auxv_from_file`, `AtHwcap::from`, and a local `baseline_hwcaps` fixture expectation with common AArch64 feature booleans set.

## Control Flow
Tests load fixture auxv files from `src/detect/test_data`, print parsed values for diagnostics, and assert that missing or empty HWCAP2 data produces the expected baseline while populated HWCAP2 data maps correctly.

## Dependencies
It depends on the Linux auxv parser and AArch64 detector internals. Tests are included only for little-endian AArch64.

## Integration Points
The module is included by `linux/aarch64.rs` under `#[cfg(test)]`.

## Risks
Fixture format and target endianness matter. Tests cover parsing, not actual hardware feature availability.

## Test/Build Signals
Passing tests signal correct handling of absent, empty, and populated HWCAP2 values.
