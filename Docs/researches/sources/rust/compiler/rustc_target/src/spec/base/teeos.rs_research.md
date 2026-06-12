# Research: sources/rust/compiler/rustc_target/src/spec/base/teeos.rs

## Purpose
Defines common TEE OS trusted-application target options.

## Important APIs/Data Structures
Exposes `opts() -> TargetOptions`. Important settings include GNU cc linker flavor, no rpath, disabled TLS, PIE, full RELRO, respected CRT static mode, abort panics, and execute-only/max-page-size/text linker args.

## Control Flow
Builds separate linker arguments for direct LLD and cc-wrapped invocations, adds both to pre-link args, then returns target options.

## Dependencies
Uses linker flavor, OS, panic strategy, RELRO, target options, and `add_link_args`.

## Integration Points
Concrete TEE OS targets inherit trusted-application linker constraints.

## Risks
Execute-only and TLS-disabled settings are loader/runtime sensitive. rpath is disabled because it assumes `-Wl` and is unsupported for C TAs.

## Test/Build Signals
TEE OS link smoke tests, loader tests for execute-only binaries, TLS-disabled checks, and panic-abort builds are relevant.
