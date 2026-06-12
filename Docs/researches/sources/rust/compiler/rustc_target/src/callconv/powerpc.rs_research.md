# Research: sources/rust/compiler/rustc_target/src/callconv/powerpc.rs

## Purpose
Implements 32-bit PowerPC ABI classification, including aggregate indirection, scalar extension, and Linux ZST special handling.

## Important APIs/Data Structures
- `classify_ret`: aggregate returns indirect; scalars extend to 32 bits.
- `classify_arg`: handles ignored ZSTs for Linux GNU/Musl/Uclibc, indirect aggregate/non-rustic arguments, and scalar extension.
- `compute_abi_info`: entry point.

## Control Flow
Return classification runs if not ignored. Argument classification is invoked even for ignored arguments because selected Linux environments pass ZSTs instead of ignoring them; those are converted with `make_indirect_from_ignore`. Non-ignored aggregate or layout-required indirect arguments become indirect. Scalars extend to 32 bits.

## Dependencies
Uses `rustc_abi::TyAbiInterface`, shared `ArgAbi`/`FnAbi`, and target spec `Env`, `Os`, and `HasTargetSpec`.

## Integration Points
Called for `Arch::PowerPC`. It complements `asm/powerpc.rs` register/clobber metadata but only works at `ArgAbi` level.

## Risks
The Linux ZST exception is target-env-specific and easy to miss in tests. All aggregate arguments are indirect here, so any ABI variant supporting by-value aggregate passing would require a new branch.

## Test/Build Signals
Tests should cover Linux ZST conversion, aggregate return and argument indirection, scalar extension, and non-Linux ignored ZST behavior.
