# Research: sources/rust-clippy/tests/ui-toml/large_include_file/large_include_file.rs

## Purpose
UI-TOML fixture that exercises Clippy behavior under the local `clippy.toml` configuration for this test directory; directly names Clippy lints such as `large_include_file`, and `literal_string_with_formatting_args`.

## Important APIs/Data Structures
functions: `main`; macro invocations/definitions: `include_bytes!`, `include_str!`, and `lint!`; crate/item attributes include `warn(clippy::large_include_file)`, `allow(clippy::literal_string_with_formatting_args)`, `allow(clippy::large_include_file)`, `doc = include_str!("too_big.txt")`, and `doc = include_str!("empty.txt")`.

## Control Flow
`main` is the primary compile-test entry point; it sequences representative expressions rather than implementing runtime behavior; branching and loop constructs are intentionally shaped to expose the lint edge cases.

## Dependencies
depends on included files or literal include macros from the same test directory.

## Integration Points
compile-test directives are embedded, including `//~^ large_include_file`; runs with a colocated `clippy.toml` or inherited UI-TOML fixture configuration; integrates with Clippy UI testing through expected diagnostics, revisions, and stderr normalization.

## Risks
renaming or reclassifying the referenced lint names would require fixture and expected-output updates; configuration key defaults or TOML parsing changes can change whether diagnostics are emitted; small syntax edits may intentionally affect exact diagnostic spans and suggestion applicability.

## Test/Build Signals
the `//@` and `//~` comments are compile-test signals for revisions, auxiliary builds, and diagnostic expectations; crate-level lint attributes configure which Clippy or rustc diagnostics should be active; passing behavior is checked by the Clippy UI-TOML test harness using this source plus directory configuration; source size is 873 bytes across 24 lines.
