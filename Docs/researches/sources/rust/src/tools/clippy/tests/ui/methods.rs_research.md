# Research: sources/rust/src/tools/clippy/tests/ui/methods.rs
## Purpose
This Rust source is a Clippy UI test that exercises the Clippy `disallowed_names` lint through focused positive and negative UI cases for disallowed names behavior. It is scoped to `sources/rust/src/tools/clippy/tests/ui/methods.rs` and uses compiletest annotations to assert diagnostic behavior. The file has 158 lines and 3 explicit diagnostic marker(s).
## Important APIs/Data Structures
- Targeted Clippy lint surface: `disallowed_names`, `default_trait_access`, `let_underscore_untyped`, `missing_docs_in_private_items`, `missing_safety_doc`, `non_ascii_literal`, `new_without_default`, `needless_pass_by_value` plus 10 more allowed/related lints.
- Crate attributes/directives: `allow( clippy::disallowed_names, clippy::default_trait_access, clippy::let_underscore_untyped, clippy::missing_docs_in_private_items, clippy::missing_safety_doc, clippy::non_ascii_literal, clippy::new_without_default, clippy::needless_pass_by_value, clippy::needless_lifetimes, clippy::elidable_lifetime_names, clippy::print_stdout, clippy::must_use_candidate, clippy::use_self, clippy::useless_format, clippy::wrong_self_convention, clippy::unused_async, clippy::unused_self, clippy::useless_vec )`.
- Local definitions: struct `Lt`, struct `Lt2`, struct `Lt3`, struct `U`, struct `V`, struct `AsyncNew`, struct `BadNew`, struct `T`, fn `new`, fn `to_something`, fn `mul`, fn `filter_next`, fn `filter_next_back`, fn `main`.
- Notable APIs and syntax under test: `next`, `collect`, `HashMap`, `HashSet`, `BTreeMap`, `VecDeque`, `Option`, `Iterator`.

## Control Flow
- Execution is organized around fn `new`, fn `to_something`, fn `mul`, fn `filter_next`, fn `filter_next_back`, fn `main`.
- Local types (struct `Lt`, struct `Lt2`, struct `Lt3`, struct `U`, struct `V`, struct `AsyncNew`, struct `BadNew`, struct `T`) provide receiver, trait, enum, or data-shape coverage for the lint.
- `main` acts as a compiletest container for expressions; most values are discarded because the diagnostic shape is the test oracle.
- Branching and loop constructs are used to separate lint-triggering forms from documented false-positive guards.
- Diagnostic expectations are embedded beside the triggering statements with `3` `//~` marker(s), so source order matters.

## Dependencies
- uses explicit imports/crates: option_helpers, std::collections::{BTreeMap, HashMap, HashSet, VecDeque}, std::ops::Mul, std::rc::{self, Rc}, std::sync::{self, Arc}, option_helpers::{IteratorFalsePositives, IteratorMethodFalsePositives}.
- depends on compiletest auxiliary crates: //@aux-build:option_helpers.rs.
- Compiletest directives present in the file: `//@aux-build:option_helpers.rs`.

## Integration Points
- Integrated as a Clippy UI fixture for `disallowed_names`; compiletest compares emitted diagnostics at `//~` markers against the corresponding stderr/suggestion baselines.
- The report path mirrors the source path so research consumers can navigate from `sources/rust/src/tools/clippy/tests/ui/methods.rs` to this document directly.

## Risks
- Changing expression structure, binding names, or comments can move `//~` annotations and invalidate diagnostic span expectations.
- Macro expansion cases are sensitive to whether Clippy reports at the call site or inside expanded code.

## Test/Build Signals
- `aux-build` directives require the named support crate(s) to be built before this fixture.
- The primary build signal is the Clippy UI comparison for `disallowed_names` diagnostics at 3 annotated location(s).
