# Research: sources/rust/compiler/rustc_target/src/spec/base/netbsd.rs

## Purpose
Defines common NetBSD target options.

## Important APIs/Data Structures
Exposes `opts() -> TargetOptions` with NetBSD OS, dynamic linking, Unix family, default libraries enabled, rpath, PIE, full RELRO, TLS, constructors section use, and DWARF v2.

## Control Flow
Returns one target options literal.

## Dependencies
Uses OS, RELRO, target options, and `cvs!`.

## Integration Points
Concrete NetBSD targets inherit these linker/runtime/debug defaults.

## Risks
`use_ctors_section` and default library behavior affect initialization and link behavior.

## Test/Build Signals
NetBSD link/init tests, TLS checks, and DWARF compatibility tests are relevant.
