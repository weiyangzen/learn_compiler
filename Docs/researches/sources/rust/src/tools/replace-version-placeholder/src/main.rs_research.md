# Research: sources/rust/src/tools/replace-version-placeholder/src/main.rs

## Purpose
This utility replaces `CURRENT_RUSTC_VERSION` placeholders in selected Rust repository subtrees with the current version string from `src/version`.

## Important APIs/Data Structures
`VERSION_PLACEHOLDER` is the marker string. `main` reads the repository root argument and version file. `filter_dirs` delegates to `tidy::walk::filter_dirs` while allowing `library/stdarch`.

## Control Flow
The program requires one argument, reads and trims `src/version`, walks `compiler`, `library`, `src/doc/rustc`, `src/doc/rustdoc`, and `src/tools/clippy`, skips files without the placeholder, and rewrites matching files with all placeholders replaced by the version string.

## Dependencies
It depends on `tidy::{t, walk}` for error-wrapping and directory traversal, plus std filesystem/path APIs.

## Integration Points
It integrates with Rust release/version maintenance by updating documentation and source references before packaging or checking versioned output.

## Risks
The rewrite is in-place and broad within selected trees. It assumes file contents are text handled by `tidy::walk_many`. Directory filtering intentionally overrides tidy's default skip for `library/stdarch`, which can increase touched surface.

## Test/Build Signals
There are no local tests. A successful run exits silently after rewriting any matching files; failure signals are panics through `tidy::t!` for missing args, unreadable version file, or write errors.
