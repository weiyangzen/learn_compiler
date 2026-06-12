# Research: sources/rust/src/tools/run-make-support/src/linker.rs

## Purpose
This module provides helpers for constructing linker invocations or linker-related paths for run-make tests.

## Important APIs/Data Structures
The file defines small utilities around platform linker behavior and exports functions used by tests through `lib.rs`.

## Control Flow
The helpers read environment or target information and build command/path values for callers. They are intentionally thin and delegate execution to shared command wrappers when a process is needed.

## Dependencies
It depends on run-make-support environment/command/target helpers and std path/string APIs.

## Integration Points
Linker-sensitive tests use this module alongside `rustc().linker(...)`, C compiler wrappers, and artifact name helpers.

## Risks
Linker behavior is highly platform-specific; thin wrappers can become stale as target defaults change. Missing environment variables surface as panics.

## Test/Build Signals
Signals are downstream linker-focused run-make tests passing on each supported platform.
