# Research: sources/rust/compiler/rustc_target/src/spec/base/illumos.rs

## Purpose
Defines common illumos target options.

## Important APIs/Data Structures
Exposes `opts() -> TargetOptions`. Important settings include Unix family, Solaris-like behavior, Unix cc linker flavor, disabled rdylib export limiting, always-on frame pointers, disabled EH frame header, and late `-lc`/`-lssp` link args.

## Control Flow
Builds late link arguments to control libc/libgcc unwinder ordering and stack protector library availability, then returns a target options literal.

## Dependencies
Uses linker flavor, frame pointer, OS, target options, and `cvs!`.

## Integration Points
Concrete illumos targets inherit these linker/runtime settings.

## Risks
Library order is intentional and linker-visible. Thread-local support is commented out due to missing cleanup registration support, so enabling it requires runtime work.

## Test/Build Signals
illumos link tests, unwinding/backtrace checks, stack protector builds, and TLS behavior checks are relevant.
