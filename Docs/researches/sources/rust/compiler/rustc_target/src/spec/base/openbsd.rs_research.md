# Research: sources/rust/compiler/rustc_target/src/spec/base/openbsd.rs

## Purpose
Defines common OpenBSD target options.

## Important APIs/Data Structures
Exposes `opts() -> TargetOptions` with OpenBSD OS, dynamic linking, Unix family, rpath, small-struct integer returns, PIE, always frame pointers, full RELRO, DWARF v2, and emulated TLS.

## Control Flow
Returns a target options literal.

## Dependencies
Uses frame pointer, OS, RELRO, TLS model, target options, and `cvs!`.

## Integration Points
Concrete OpenBSD targets inherit these ABI, TLS, and linker defaults.

## Risks
Always frame pointers and emulated TLS are compatibility decisions. Struct-return behavior is FFI-visible.

## Test/Build Signals
OpenBSD link tests, TLS tests, frame-pointer/codegen checks, and FFI struct-return tests are useful.
