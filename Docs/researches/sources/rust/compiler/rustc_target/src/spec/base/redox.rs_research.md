# Research: sources/rust/compiler/rustc_target/src/spec/base/redox.rs

## Purpose
Defines common Redox target options.

## Important APIs/Data Structures
Exposes `opts() -> TargetOptions` with Redox OS, relibc env, dynamic linking, Unix family, rpath, PIE, full RELRO, TLS, static CRT default/respected, disabled CRT static dylibs, and late `-lgcc`.

## Control Flow
Returns a target options literal with GNU cc late link args.

## Dependencies
Uses linker flavor, OS/env, RELRO, target options, and `cvs!`.

## Integration Points
Concrete Redox targets inherit relibc and libgcc link behavior.

## Risks
Static CRT defaults and explicit `-lgcc` affect distribution and link compatibility.

## Test/Build Signals
Redox link tests, static CRT option checks, TLS checks, and libgcc dependency validation are relevant.
