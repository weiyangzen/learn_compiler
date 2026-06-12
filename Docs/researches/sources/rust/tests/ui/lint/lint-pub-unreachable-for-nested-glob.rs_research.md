# Research: sources/rust/tests/ui/lint/lint-pub-unreachable-for-nested-glob.rs

## Purpose
lint-pub-unreachable-for-nested-glob.rs is a check-pass UI test for Rust UI lint coverage. It exercises unreachable_pub, check_pass behavior using a compact Rust crate whose comments and attributes define the expected compiler lint behavior.

## Important APIs/Data Structures
- lint controls: unreachable_pub
- crate attributes: #![deny(unreachable_pub)]
- declared items: use self, mod m1, use self, mod m2, struct Item1, struct Item2, plus 2 more

## Control Flow
- Source-level flow centers on top-level item checking and lint-level propagation.
- Key declarations encountered by the compiler include use self, mod m1, use self, mod m2, struct Item1, struct Item2, plus 2 more.
- Because there are no inline expected diagnostics, the test primarily verifies that compilation reaches the requested pass/run mode without unexpected lint failures.

## Dependencies
- imports: pub use self::m1::*, pub use self::m2::*, pub use self::o1::{ Item42, Item24 }, pub use self::o2::{ Item42, Item24 }

## Integration Points
- Compiled by the Rust UI test harness from `tests/ui/lint`, with `//@` directives controlling revisions, flags, auxiliary crates, run mode, and annotation requirements.
- Crate/item lint attributes provide the primary integration point with rustc lint-level resolution.

## Risks
- main risk is drift between the encoded lint expectation and rustc diagnostic behavior

## Test/Build Signals
- UI directives: //@ check-pass
- No inline `//~` diagnostics; success is inferred from check-pass/run-pass or absence of unexpected lint output.
