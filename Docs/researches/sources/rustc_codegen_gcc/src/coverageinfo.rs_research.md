# Research: sources/rustc_codegen_gcc/src/coverageinfo.rs

## Purpose

`coverageinfo.rs` provides the GCC backend implementation hook for rustc coverage instrumentation, but the hook is currently a stub.

## Important APIs/Data Structures

- `CoverageInfoBuilderMethods` is implemented for `Builder`.
- `add_coverage()` accepts an `Instance` and `CoverageKind` but does not emit any GCC code or metadata.

## Control Flow

There is no effective control flow beyond receiving coverage callbacks from rustc's MIR codegen path and returning immediately.

## Dependencies

The file depends on rustc coverage MIR types, `Instance`, `CoverageInfoBuilderMethods`, and the local `Builder` type.

## Integration Points

When rustc SSA lowering encounters coverage statements, this implementation is the backend-specific dispatch point. It sits beside the main builder implementation in `builder.rs`.

## Risks

Coverage support is incomplete. Builds that request coverage may compile without expected counters, maps, or runtime integration. Because the method is silent, missing coverage output may be noticed only by coverage tests or tooling output.

## Test/Build Signals

Signals include compiling with coverage instrumentation flags and checking for expected coverage maps/counters and runtime profile output. Current expected behavior should be treated as unsupported until this method is implemented.
