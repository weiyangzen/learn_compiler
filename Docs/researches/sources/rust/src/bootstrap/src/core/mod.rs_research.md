# Research: sources/rust/src/bootstrap/src/core/mod.rs

## Purpose
This file declares the public internal module layout for `bootstrap::core`.

## Important APIs/Data Structures
- It exposes `android`, `build_steps`, `builder`, `config`, `debuggers`, `download`, `metadata`, and `sanity` as `pub(crate)` modules.

## Control Flow
There is no runtime logic. Rust module resolution uses this file to compile and expose the core bootstrap subsystem.

## Dependencies
The file depends on the existence of the declared sibling modules.

## Integration Points
All listed files except this one live under modules declared here. Higher-level bootstrap code imports core functionality through these module paths.

## Risks
Renaming or removing a module declaration breaks imports across bootstrap. Visibility is crate-wide, so reducing visibility could break internal users.

## Test/Build Signals
Compilation is the main signal. If a module path or file is missing, the bootstrap crate will fail to compile immediately.
