# Research: sources/rust/src/tools/tidy/src/pal.rs

## Purpose

`pal.rs` enforces platform-abstraction boundaries in the standard library. It discourages platform-specific `cfg` usage outside approved `std::sys`, `std::os`, panic/unwind, and other exception paths.

## Important APIs and Data Structures

The public API is `check(library_path, tidy_ctx)`. Important helpers are `check_cfgs` and `parse_cfgs`. `EXCEPTION_PATHS` lists allowed platform-specific locations. The parser returns `(byte_index, cfg_text)` pairs for `cfg(...)` and `cfg!(...)`.

## Control Flow

`check` verifies the library parent looks like a Rust root by checking `x.py`, walks Rust files under `library`, skips exception paths, tests, and benches, and calls `check_cfgs`. `check_cfgs` extracts cfg expressions, records sanity flags for `target_arch` and `cfg!`, ignores non-platform cfgs, doc-comment-preceded cfgs, and test cfgs, then reports platform-specific cfgs with line numbers. The top-level check asserts the sanity markers were observed.

## Dependencies

Dependencies are `crate::walk::{filter_dirs, walk}`, diagnostics, and standard path/string APIs. It relies on textual parsing rather than rustc AST parsing.

## Integration Points

`main.rs` runs this check against `library_path`. It is part of standard-library organization policy and complements code review for platform-specific changes.

## Risks

The `cfg` parser is heuristic and may miss or misread unusual syntax, comments, or strings. The hard-coded exception list requires maintenance as platform-specific code is moved. The sanity asserts can panic if the checked tree no longer contains expected marker patterns.

## Test and Build Signals

`x test tidy` reports `platform-specific cfg` errors with relative library paths and line numbers. Passing tidy indicates no unapproved platform cfgs were found by the heuristic scanner.
