# Research: sources/rust/src/tools/miri/src/shims/x86/bmi.rs

## Purpose

This file emulates selected x86 BMI LLVM intrinsics for Miri. It implements bit extract, zero-high-bits, parallel bit extract, and parallel bit deposit for 32-bit and 64-bit forms.

## Important APIs/data structures

- `EvalContextExt::emulate_x86_bmi_intrinsic` dispatches `llvm.x86.bmi.*` names.
- The dispatcher parses `.32` and `.64` suffixes and normalizes the operation name.
- Supported normalized operations are `bextr`, `bzhi`, `pext`, and `pdep`.
- Target-feature mapping is explicit: `bextr` requires `bmi1`; the other supported operations require `bmi2`.

## Control flow

The dispatcher strips the BMI prefix, determines operand width from the suffix, validates the target feature, and rejects 64-bit forms on non-`x86_64` targets by returning `NotSupported`.

It reads two scalar operands as either `u32` widened to `u64` or native `u64`, computes the requested bit operation, then writes a result of the original width. `bextr` uses low eight bits of the second operand as start and the next eight bits as length. `bzhi` keeps low bits below an index. `pext` iterates set mask bits from least significant to most significant and compacts selected source bits. `pdep` does the inverse, depositing low source bits into set mask positions.

## Dependencies

The file depends on `rustc_target::spec::Arch` for 64-bit target gating, `rustc_abi::CanonAbi`, and Miri scalar read/write helpers. It uses standard integer bit operations and wrapping shifts/subtractions to match edge behavior.

## Integration points

`x86/mod.rs` delegates names beginning with `bmi.` to this file. The return convention follows the common intrinsic shim contract: handled operations write `dest` and return `NeedsReturn`; unknown operations return `NotSupported`.

## Risks

The name is `bmi`, but most operations are gated as `bmi2`, which is intentional per the comment about LLVM's namespace. Incorrect suffix parsing would misclassify width. Operations use 64-bit internal arithmetic for both widths, then narrow for 32-bit results.

Only four BMI-family operations are implemented. Unsupported operations fall back to general unsupported intrinsic handling.

## Test/build signals

There are no local tests. The main runtime checks are target-feature validation, architecture gating for 64-bit forms, lenient signature validation, and integer conversion checks before writing the result.
