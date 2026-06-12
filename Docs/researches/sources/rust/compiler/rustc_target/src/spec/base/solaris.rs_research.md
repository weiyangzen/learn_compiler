# Research: sources/rust/compiler/rustc_target/src/spec/base/solaris.rs

## Purpose
Defines common Solaris target options.

## Important APIs/Data Structures
Exposes `opts() -> TargetOptions` with Solaris OS, dynamic linking, rpath, Unix family, Solaris-like behavior, Unix cc linker flavor, disabled rdylib export limiting, and no EH frame header.

## Control Flow
Returns one target options literal.

## Dependencies
Uses linker flavor, OS, target options, and `cvs!`.

## Integration Points
Concrete Solaris targets inherit these linker and platform behavior settings.

## Risks
Disabled export limiting and EH frame header reflect linker/platform support and can affect dynamic library symbol exposure and unwinding metadata.

## Test/Build Signals
Solaris link tests, rdylib export behavior checks, and unwind/backtrace checks are relevant.
