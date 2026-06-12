# Research: sources/rust/library/stdarch/crates/intrinsic-test/missing_arm.txt

## Purpose

`missing_arm.txt` is the ARM/AArch32 skip list for generated intrinsic tests.

## Important APIs/Data Structures

The file contains categories for intrinsics documented as A32 but implemented only for A64, Clang backend ICE cases, stdarch A64-only implementations, and other unsupported forms. Entries include many polynomial, reinterpret, FP16, complex multiply, and conversion intrinsics.

## Control Flow

When supplied as `--skip`, the common CLI parser converts non-comment lines to names and `ArmArchitectureTest::create` removes those intrinsics before sampling and generation.

## Dependencies

Dependencies are the CLI skip parser and ARM JSON-derived intrinsic names; the file is data-only.

## Integration Points

It integrates with ARMv7 or AArch32 generator runs to keep generated comparison crates aligned with what Clang and stdarch can actually compile and execute.

## Risks

Risks include the long list becoming stale, A64/A32 support assumptions changing, and hidden coverage gaps when skipped intrinsics become testable.

## Test/Build Signals

Test/build signals are successful ARM generated C and Rust builds when this skip list is used, especially avoiding known Clang ICE and A64-only intrinsic mismatches.
