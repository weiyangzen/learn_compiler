# Research: sources/rust/src/tools/clippy/clippy_lints_internal/src/unsorted_clippy_utils_paths.rs

## Purpose
This early lint checks that constants in `utils::paths` are lexically sorted, preserving tidy organization in Clippy utility path definitions.

## Important APIs/Data Structures
The pass is `UnsortedClippyUtilsPaths` for `UNSORTED_CLIPPY_UTILS_PATHS`. It works directly over AST `Crate`, `ItemKind`, and `ModKind::Loaded` nodes.

## Control Flow
`check_crate` searches the crate's top-level items for a module named `utils`, then its loaded subitems for a module named `paths`. It iterates the path module's items, compares each item's identifier string with the previous one, and emits a lint when the current name should have appeared earlier.

## Dependencies
It uses `clippy_utils::diagnostics::span_lint`, `clippy_utils::sym`, and rustc AST early-lint APIs.

## Integration Points
Registered in `lib.rs` as an early pass. It is specifically shaped around Clippy's module layout and is not a general sorting lint.

## Risks
The code expects items in the `paths` module to have identifiers. If the module shape changes or includes non-constant items without idents, the expectation can fail. It only checks loaded inline modules.

## Test/Build Signals
Tests should include an intentionally out-of-order `utils::paths` constant and verify the diagnostic span lands on the later misplaced item.
