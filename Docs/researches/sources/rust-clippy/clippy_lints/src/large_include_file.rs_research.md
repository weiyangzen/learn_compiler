# Research: sources/rust-clippy/clippy_lints/src/large_include_file.rs

## Purpose
`large_include_file.rs` implements `LARGE_INCLUDE_FILE`. It reports large files included through `include_str!`, `include_bytes!`, or doc attributes expanded from those macros, to avoid accidentally bloating binaries or documentation metadata.

## Important APIs/data structures
`LargeIncludeFile` stores `max_file_size` from `Conf.max_include_file_size`. It implements both `LateLintPass` and `EarlyLintPass`, because normal expression literals and expanded doc attributes are visible at different compiler phases.

## Control flow
The late `check_expr` inspects string and byte string literals, compares their expanded length with the threshold, identifies the root macro call, and emits only for diagnostic include macros. The early `check_attribute` handles `#[doc = include_str!(...)]` or `include_bytes!` after expansion by checking doc string length and source snippets that still reveal the include macro form.

## Dependencies
The lint depends on macro-call tracing, literal data, early attribute structures, doc string extraction, source snippets, and diagnostic helpers.

## Integration points
`lib.rs` registers `LargeIncludeFile::new(conf)` in both the early and late pass arrays. This dual registration is intentional and is the main integration detail for this file.

## Risks
The attribute path relies on source snippet parsing because the include macro has already expanded. It intentionally only checks top-level attribute macro usage and recognized include macros.

## Test/build signals
Tests should cover include_str, include_bytes, under/over threshold, doc attributes, non-include string literals, macro wrappers, and expansion filtering. Build risks include attribute representation and macro diagnostic item changes.
