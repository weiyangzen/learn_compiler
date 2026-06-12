# Research: sources/rust/compiler/rustc_target/src/spec/base/hermit.rs

## Purpose
Defines common Hermit target options.

## Important APIs/Data Structures
Exposes `opts() -> TargetOptions` with `rust-lld`, GNU LLD flavor, initial-exec TLS, PIE/static PIE, TLS enabled, and abort panics.

## Control Flow
Returns a `TargetOptions` literal.

## Dependencies
Uses linker flavor, OS, panic strategy, TLS model, and target options.

## Integration Points
Used by Hermit concrete targets for unikernel-style static/PIE linking.

## Risks
TLS model and PIE defaults must match Hermit loader/runtime expectations.

## Test/Build Signals
Hermit target link smoke tests, TLS tests, and static PIE executable checks are relevant.
