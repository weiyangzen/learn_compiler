# Research: sources/rust/compiler/rustc_target/src/spec/base/motor.rs

## Purpose
Defines common Motor OS target options.

## Important APIs/Data Structures
Exposes `opts() -> TargetOptions` with Motor OS, executable support, disabled compiler-level TLS, non-leaf frame pointers, GNU cc linker flavor, `motor_start` entry args, abort panic strategy, inline stack probes, and stack protector support.

## Control Flow
Builds pre-link args for entry symbol and abort symbol retention, then returns a target options literal.

## Dependencies
Uses linker flavor, frame pointer, OS, panic strategy, stack probe type, and target options.

## Integration Points
Concrete Motor targets use this to match OS-level TLS and startup conventions.

## Risks
The target intentionally disables Rust/ELF TLS because TLS is handled at OS level. Entry symbol flags are required for startup.

## Test/Build Signals
Motor link smoke tests, entry symbol validation, TLS behavior checks, and stack protector tests are useful.
