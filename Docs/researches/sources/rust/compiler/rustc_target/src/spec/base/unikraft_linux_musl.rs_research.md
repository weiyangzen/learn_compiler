# Research: sources/rust/compiler/rustc_target/src/spec/base/unikraft_linux_musl.rs

## Purpose
Defines base options for Unikraft Linux-musl targets.

## Important APIs/Data Structures
Exposes `opts() -> TargetOptions` with Linux OS, musl env, `unikraft` vendor, `kraftld` linker, static relocation, Unix family, TLS enabled, and abort panics.

## Control Flow
Returns a target options literal.

## Dependencies
Uses environment/OS, panic strategy, relocation model, target options, and `cvs!`.

## Integration Points
Concrete Unikraft targets use this base to route linking through `kraftld`.

## Risks
Static relocation and custom linker are core assumptions; TLS and musl settings must match Unikraft runtime support.

## Test/Build Signals
Unikraft link smoke tests with `kraftld`, TLS checks, and static relocation codegen tests are relevant.
