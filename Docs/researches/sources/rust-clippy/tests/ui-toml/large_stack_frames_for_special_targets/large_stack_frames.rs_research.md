# Research: sources/rust-clippy/tests/ui-toml/large_stack_frames_for_special_targets/large_stack_frames.rs

## Purpose
UI-TOML fixture that exercises Clippy behavior under the local `clippy.toml` configuration for this test directory; directly names Clippy lints such as `large_stack_frames`.

## Important APIs/Data Structures
functions: `main_test`; crate/item attributes include `warn(clippy::large_stack_frames)`, `cfg(test)`, `expect(clippy::large_stack_frames)`, and `test`.

## Control Flow
`main` is the primary compile-test entry point; it sequences representative expressions rather than implementing runtime behavior; branching and loop constructs are intentionally shaped to expose the lint edge cases.

## Dependencies
uses cfg gates `test`.

## Integration Points
compile-test directives are embedded, including `//@compile-flags: --test`, and `//@check-pass`; runs with a colocated `clippy.toml` or inherited UI-TOML fixture configuration; integrates with Clippy UI testing through expected diagnostics, revisions, and stderr normalization.

## Risks
renaming or reclassifying the referenced lint names would require fixture and expected-output updates; configuration key defaults or TOML parsing changes can change whether diagnostics are emitted; small syntax edits may intentionally affect exact diagnostic spans and suggestion applicability.

## Test/Build Signals
the `//@` and `//~` comments are compile-test signals for revisions, auxiliary builds, and diagnostic expectations; crate-level lint attributes configure which Clippy or rustc diagnostics should be active; passing behavior is checked by the Clippy UI-TOML test harness using this source plus directory configuration; source size is 334 bytes across 13 lines.
