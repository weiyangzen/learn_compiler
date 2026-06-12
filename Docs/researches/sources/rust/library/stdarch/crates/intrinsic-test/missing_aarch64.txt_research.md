# Research: sources/rust/library/stdarch/crates/intrinsic-test/missing_aarch64.txt

## Purpose

`missing_aarch64.txt` is a skip list of AArch64 intrinsics that should be excluded from generated intrinsic comparison tests.

## Important APIs/Data Structures

The file is line-oriented data: comments describe categories such as unsupported QEMU instructions, intrinsics not implemented in stdarch, and a Clang issue; non-comment lines are intrinsic names such as `vamin_f16`, `vluti2_lane_u8`, and `vcvtad_s32_f64`.

## Control Flow

When passed through the CLI `--skip` option, `ProcessedCli::new` reads the file, drops lines containing `#`, trims names, and architecture creation filters out matching intrinsics.

## Dependencies

Dependencies are the common CLI skip-file parser and ARM test generation filters; the file itself has no code dependencies.

## Integration Points

It integrates with AArch64 runs of `intrinsic-test` to keep known unsupported or broken cases out of generated C/Rust comparison crates.

## Risks

Risks include stale entries hiding fixed implementations, comments being parsed only by containing `#` anywhere on the line, and missing newly broken intrinsics causing generated tests to fail.

## Test/Build Signals

Test/build signals are successful AArch64 generation with this file supplied to `--skip` and absence of illegal-instruction or known Clang/stdarch failures in the generated test suite.
