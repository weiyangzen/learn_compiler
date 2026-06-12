# Research: sources/rust/src/tools/clippy/clippy_lints/src/large_include_file.rs

## Purpose
This file implements `LARGE_INCLUDE_FILE`, a restriction lint for large `include_str!` or `include_bytes!` expansions. It flags embedded files that can unexpectedly increase binary size, including large doc attributes sourced through include macros.

## Important APIs/Data Structures
The pass is `LargeIncludeFile`, configured by `Conf::max_include_file_size`. It implements both `LateLintPass` for expanded string/byte literals and `EarlyLintPass` for attributes. It uses `root_macro_call_first_node` to trace literals back to include macros and source snippets to inspect doc attribute syntax.

## Control Flow
Late checking looks for string or byte-string literals, measures their expanded length, verifies the root macro is `include_str!` or `include_bytes!`, and reports when length exceeds the configured maximum. Early attribute checking looks for non-expanded doc attributes whose `doc` value is already a large included string and confirms the original snippet starts with an include macro before linting.

## Dependencies
Dependencies include Clippy macro utilities, rustc AST/HIR literal and attribute forms, diagnostic macro symbols, source snippets, and Clippy diagnostics.

## Integration Points
`lib.rs` registers `LargeIncludeFile::new(conf)` in both early and late pass arrays. This dual registration is intentional because normal expressions and doc attributes become visible at different compilation stages.

## Risks
Attribute detection is snippet-sensitive because include macros in attributes are already expanded when inspected. The pass avoids recursing into nested attribute macro structure because rustc currently limits top-level macro usage there.

## Test/Build Signals
Tests should cover `include_str!`, `include_bytes!`, doc include attributes, below-threshold files, unrelated string literals, macro-generated includes, and exact maximum-boundary behavior. Build signals include both early and late pass registration.
