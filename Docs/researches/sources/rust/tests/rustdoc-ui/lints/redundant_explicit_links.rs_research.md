# Research: sources/rust/tests/rustdoc-ui/lints/redundant_explicit_links.rs

## Purpose
This source is a rustdoc lint emission and lint-level handling test focused on redundant explicit links. The file contains 81 documentation-comment lines, so rustdoc parsing of comments is central to the case.
Key local themes: `rustdoc`, `lint`.

## Important APIs and Data Structures
Primary declared Rust items are `fn dummy_target`, `fn should_warn_inline`, `fn should_not_warn_inline`, `fn should_warn_reference_unknown`, `fn should_not_warn_reference_unknown`, `fn should_warn_reference`, `fn should_not_warn_reference`.
Attributes shape the test surface: `#![deny(rustdoc::redundant_explicit_links)`.
Documented links or markdown references include `[dummy_target](dummy_target)`, `[\`dummy_target\`](dummy_target)`, `[Vec](Vec)`, `[\`Vec\`](Vec)`, `[Vec](std::vec::Vec)`, `[\`Vec\`](std::vec::Vec)`, `[std::vec::Vec](Vec)`, `[\`std::vec::Vec\`](Vec)`, `[std::vec::Vec](std::vec::Vec)`, `[\`std::vec::Vec\`](std::vec::Vec)`.
Representative first code token: `pub fn dummy_target() {}`.

## Control Flow
The UI harness invokes rustdoc or rustc with the directives at the top of the file. The declared items (`fn dummy_target`, `fn should_warn_inline`, `fn should_not_warn_inline`, `fn should_warn_reference_unknown`, `fn should_not_warn_reference_unknown`, `fn should_warn_reference`, `fn should_not_warn_reference`) create the namespace, type, or diagnostic context under test. The harness validates that command-line options, generated output mode, or pass/fail status matches the directives.

## Dependencies
It depends on the rustdoc UI compiletest harness, including `.stderr`/`.stdout` comparison and rustdoc-specific flag handling.

## Integration Points
Integration points are rustdoc lint registration, lint-level propagation, and rendered diagnostic text.

## Risks
The main risk is accidental broadening or weakening of the regression so it no longer covers the intended rustdoc path.

## Test and Build Signals
Compiletest/rustdoc directives include `run-rustfix`. No inline `//~` diagnostic expectations were found in the source. Crate/item attributes observed include `#![deny(rustdoc::redundant_explicit_links)`. The file has 158 lines, giving a compact UI-test surface for golden-output review.
