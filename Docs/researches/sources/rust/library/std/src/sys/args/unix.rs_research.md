# Research: sources/rust/library/std/src/sys/args/unix.rs

## Purpose
Provides Unix/Hermit command-line argument initialization and retrieval from C `argc`/`argv`, with platform-specific storage for startup values.

## Important APIs/Data Structures
Re-exports common `Args`, defines unsafe `init(argc, argv)`, `args()`, and target-specific `imp` modules that retain or expose `argc_argv`.

## Control Flow
`init` passes startup argc/argv to the platform implementation. `args` reads the current argc/argv, iterates until argc or the first null pointer, converts C strings to `OsStringExt::from_vec`, and returns `Args::new`.

## Dependencies
Depends on `CStr`, Unix or Hermit `OsStringExt`, raw C argv pointers, and per-target init-array/storage logic.

## Integration Points
Selected by `args/mod.rs` for Unix-family targets and Hermit. It supports runtime startup code that calls `init` before higher-level `std::env::args` access.

## Risks
The code trusts argv pointers from runtime startup. It intentionally stops at the first null because some C parsers mutate argv. Apple behavior differs, as noted in comments.

## Test/Build Signals
Build signals are target-specific cfg branches for argv retrieval. Tests should cover null truncation, modified argv, and platform init paths.
