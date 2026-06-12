# Research: sources/rust/compiler/rustc_target/src/spec/base/dragonfly.rs

## Purpose
Defines common DragonFly BSD target options.

## Important APIs/Data Structures
Exposes `opts() -> TargetOptions` with `os: Dragonfly`, dynamic linking, Unix family, rpath, PIE, full RELRO, TLS, and DWARF v2.

## Control Flow
Single `TargetOptions` literal with DragonFly defaults.

## Dependencies
Uses OS, RELRO, target options, and `cvs!`.

## Integration Points
Concrete DragonFly target specs inherit these OS/linking/debug defaults.

## Risks
RELRO/PIE and DWARF version defaults affect binary compatibility and debugger behavior.

## Test/Build Signals
DragonFly target build/link smoke tests and debug-info compatibility checks are relevant.
