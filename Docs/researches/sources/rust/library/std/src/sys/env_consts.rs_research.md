# Research: sources/rust/library/std/src/sys/env_consts.rs

## Purpose
Defines target-specific constants for OS family/name and dynamic library/executable naming conventions.

## Important APIs/Data Structures
Defines macro `cfg_unordered!` and many mutually exclusive `pub mod os` blocks with constants `FAMILY`, `OS`, `DLL_PREFIX`, `DLL_SUFFIX`, `DLL_EXTENSION`, `EXE_SUFFIX`, and `EXE_EXTENSION`.

## Control Flow
The macro emits each cfg block and a fallback guarded by the negation of all listed cfgs, avoiding `cfg_select!` precedence. At compile time exactly one `os` module should apply for a target.

## Dependencies
Depends only on Rust cfg evaluation. No runtime dependencies are present.

## Integration Points
Feeds higher-level `std::env::consts` values and naming logic for dynamic libraries/executables across targets.

## Risks
Entries must remain sorted and mutually exclusive. Incorrect suffixes or families affect user-visible constants and platform-specific path/tool behavior.

## Test/Build Signals
Build signal is cfg exclusivity. Tests should assert expected `env::consts` values for supported targets and ensure new targets add explicit entries when needed.
