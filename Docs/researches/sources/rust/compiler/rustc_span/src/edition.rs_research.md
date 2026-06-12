# Research: sources/rust/compiler/rustc_span/src/edition.rs

## Purpose
`edition.rs` defines the Rust edition enum and small helpers for parsing, formatting, lint naming, stability checks, and "at least edition X" feature gates. It centralizes the edition ordering used by span contexts and compiler logic.

## Important APIs/Data Structures
- `Edition` variants are `Edition2015`, `Edition2018`, `Edition2021`, `Edition2024`, and permanently unstable `EditionFuture`.
- `ALL_EDITIONS` lists variants from oldest to newest.
- `EDITION_NAME_LIST` is the command-line/display grammar string `<2015|2018|2021|2024|future>`.
- `DEFAULT_EDITION` is `Edition2015`; `LATEST_STABLE_EDITION` is `Edition2024`.
- `Display` prints the canonical edition spelling.
- `FromStr` parses the canonical spelling into an `Edition`.
- Helper methods include `lint_name`, `is_stable`, `is_rust_2015`, and `at_least_rust_2018/2021/2024/edition_future`.

## Control Flow
The enum derives `PartialOrd`, so the source order is the semantic order. The `at_least_*` helpers use direct comparisons against variants. Formatting, parsing, stability checks, and lint-name lookup are all simple matches over the enum.

Adding an edition requires updating the enum, `ALL_EDITIONS`, `EDITION_NAME_LIST`, session helper functions elsewhere, and Cargo's parallel enum, as documented in the file comment.

## Dependencies
- `std::fmt` and `std::str::FromStr` provide display and parsing integration.
- `rustc_macros::{Encodable, BlobDecodable, StableHash}` support metadata and stable hashing.
- Consumers in `lib.rs` and `hygiene.rs` store editions in session globals and expansion data.

## Integration Points
- `SessionGlobals::new` seeds `HygieneData` with a root expansion for the selected edition.
- `Span::edition` and `SyntaxContext::edition` report the edition associated with the outer expansion context.
- Lints and compatibility diagnostics use `lint_name`.
- Command-line parsing and diagnostics can use `FromStr`, `Display`, and `EDITION_NAME_LIST`.

## Risks
- Variant order is semantically significant; reordering editions breaks `at_least_*`.
- `EditionFuture` is intentionally unstable and must remain feature-gated at use sites.
- Adding a new stable edition without updating all constants and downstream mirrors creates inconsistent CLI, lint, and Cargo behavior.
- `FromStr` accepts only exact canonical strings.

## Test/Build Signals
- Edition parsing and command-line tests should catch missing `FromStr` or `EDITION_NAME_LIST` updates.
- Compatibility lint tests should reflect `lint_name` changes.
- Builds involving Cargo/rustc edition synchronization are the main signal for enum drift.
