# Research: sources/rust/compiler/rustc_target/src/spec/base/l4re.rs

## Purpose
Defines common L4Re target options.

## Important APIs/Data Structures
Exposes `opts() -> TargetOptions` with `os: L4Re`, `env: Uclibc`, `l4-bender` linker, Unix family, static relocation, and abort panics.

## Control Flow
Returns a `TargetOptions` literal.

## Dependencies
Uses linker flavor, OS/env, panic strategy, relocation model, target options, and `cvs!`.

## Integration Points
Concrete L4Re targets use this for static uClibc-based linking.

## Risks
The custom linker and static relocation model are central assumptions; using a different toolchain likely needs option changes.

## Test/Build Signals
L4Re link smoke tests with `l4-bender` and panic-abort no-unwind builds are useful.
