# Research: sources/rust/src/librustdoc/passes/check_doc_test_visibility.rs

## Purpose

This pass enforces visibility-related doctest lints. It reports public items missing examples under the unstable `MISSING_DOC_CODE_EXAMPLES` lint and private items that contain doctests under `PRIVATE_DOC_TESTS`.

## Important APIs and Data Structures

- `CHECK_DOC_TEST_VISIBILITY` is the pass descriptor.
- `DocTestVisibilityLinter` walks cleaned items and calls `look_for_tests`.
- `Tests` implements `crate::doctest::DocTestVisitor` and counts Rust code blocks that are not ignored.
- `should_have_doc_example` defines which public items are expected to include examples.
- `look_for_tests` emits lint diagnostics for missing examples or private doctests.

## Control Flow

The pass visits every item, extracts its rendered documentation string, and scans for testable code blocks. If no tests are found and the feature gate is enabled, `should_have_doc_example` checks visibility, item kind, parent trait impl status, `doc(hidden)`, derive expansion, and lint level before emitting `MISSING_DOC_CODE_EXAMPLES`. If tests exist on a non-exported item, it emits `PRIVATE_DOC_TESTS`.

## Dependencies

The file depends on `clean`, `DocContext`, `DocVisitor`, rustc HIR, lint level sources, diagnostic derive macros, `inherits_doc_hidden`, and markdown test discovery (`find_testable_code`, `LangString`, `Ignore`, `MdRelLine`, `ErrorCodes`).

## Integration Points

- `calculate_doc_coverage` reuses `Tests` and `should_have_doc_example` for coverage metrics.
- `lint.rs` declares the emitted rustdoc lints.
- The doctest markdown scanner provides the exact definition of testable examples.

## Risks

The policy intentionally excludes many item kinds and trait-impl members, so new public item types must be reviewed. `expect_def_id` assumes eligible items map to real definitions. The unstable example lint is feature-gated, so tests must cover both enabled and disabled modes.

## Test and Build Signals

Rustdoc UI lint tests should cover public missing examples, private doctests, ignored code blocks, `doc(hidden)`, derive expansions, and trait impl exclusions. Build errors catch diagnostic or HIR API drift.
