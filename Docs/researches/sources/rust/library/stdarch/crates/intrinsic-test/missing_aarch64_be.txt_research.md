# Research: sources/rust/library/stdarch/crates/intrinsic-test/missing_aarch64_be.txt

## Purpose

`missing_aarch64_be.txt` is the big-endian AArch64 skip list for generated intrinsic comparison tests.

## Important APIs/Data Structures

The data groups big-endian-specific bad codegen cases, shared AArch64 QEMU unsupported instructions, stdarch gaps, and Clang breakages. It includes names such as `vcmla_lane_f16`, `vdot_lane_s32`, `vscaleq_f64`, and `vcvth_s16_f16`.

## Control Flow

The file is consumed through the same CLI skip flow as other missing lists: trim lines, ignore comment-containing lines, and filter matching intrinsic names during architecture creation.

## Dependencies

Dependencies are `ProcessedCli::new` and ARM intrinsic filtering; comments reference external compiler or emulator behavior but are not parsed semantically.

## Integration Points

It integrates specifically with `aarch64_be` runs to avoid failures caused by endian-specific LLVM/Clang codegen and common AArch64 unsupported cases.

## Risks

Risks are duplicated shared entries drifting from `missing_aarch64.txt`, stale compiler-bug workarounds, and coarse comment filtering if an intrinsic name ever contains `#`.

## Test/Build Signals

Build/test signals are successful generated big-endian AArch64 test crates when this skip list is supplied and reduced noise from known LLVM or QEMU failures.
