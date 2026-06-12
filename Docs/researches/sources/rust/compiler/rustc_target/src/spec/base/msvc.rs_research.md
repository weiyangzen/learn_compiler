# Research: sources/rust/compiler/rustc_target/src/spec/base/msvc.rs

## Purpose
Defines common MSVC/COFF target options shared by Windows MSVC and UEFI MSVC-style targets.

## Important APIs/Data Structures
Exposes `opts() -> TargetOptions`. Important settings include MSVC linker flavor, `/NOLOGO`, Windows/MSVC-like flags, COFF binary/archive formats, small-struct integer returns, no GDB scripts, PDB debuginfo, and packed split debuginfo only.

## Control Flow
Builds MSVC pre-link args and returns a target options literal.

## Dependencies
Uses `Cow`, binary/debug/split-debug/linker flavor enums, and target options.

## Integration Points
Used by `windows_msvc` and `uefi_msvc` bases for shared COFF/MSVC behavior.

## Risks
Debug format and split-debuginfo support are tightly tied to MSVC tooling. `abi_return_struct_as_int` affects FFI.

## Test/Build Signals
MSVC link tests, PDB generation tests, split debuginfo checks, and struct-return ABI tests are relevant.
