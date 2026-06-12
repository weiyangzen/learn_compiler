# Research: sources/rust/compiler/rustc_target/src/spec/base/freebsd.rs

## Purpose
Defines common FreeBSD target options.

## Important APIs/Data Structures
Exposes `opts() -> TargetOptions` with dynamic linking, Unix family, rpath, respected CRT static mode, PIE, full RELRO, TLS, small-struct integer returns, and DWARF v2.

## Control Flow
Returns one `TargetOptions` literal.

## Dependencies
Uses OS, RELRO, target options, and `cvs!`.

## Integration Points
Concrete FreeBSD targets use these defaults for ELF linking and ABI behavior.

## Risks
`abi_return_struct_as_int` is FFI-visible on 32-bit style ABIs. CRT-static behavior must match FreeBSD toolchain support.

## Test/Build Signals
FreeBSD build/link tests, FFI struct-return tests, and static CRT option tests provide coverage.
