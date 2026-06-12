# Research: sources/rust/tests/ui/attributes/rustc_confusables.rs

## Purpose
This diagnostic UI test exercises attribute parsing, placement, validation, expansion, or diagnostics in `sources/rust/tests/ui/attributes/rustc_confusables.rs`. It enables `rustc_attrs`.

## Important APIs/Data Structures
Named items and implementation surfaces: `main`, `baz`, `qux`, `quux`, `not_inherent_impl_method`, `Bar`, `impl Bar`.
Attributes and feature gates: `feature`, `rustc_confusables`.

## Control Flow
Observed control-flow and semantic triggers: `trait implementations`.
Inline diagnostics/signals: `^ ERROR no method named`, `| HELP there is a method `insert` with a similar name`, `| HELP you might have meant to use `insert``, `| HELP you might have meant to use `pull``, `^ ERROR expected at least one confusable name`, `^ ERROR malformed `rustc_confusables` attribute input`, `| HELP must be of the form`, `^ ERROR malformed `rustc_confusables` attribute input [E0539]`, `^ ERROR attribute cannot be used on`, `| HELP can only be applied to`; plus 1 more.

## Dependencies
Imports and external crates: `rustc_confusables_across_crate::BTreeSet`, `rustc_confusables_across_crate`.
Compile-test directives: `aux-build: rustc_confusables_across_crate.rs`.

## Integration Points
This file connects to cross-crate linkage through `extern crate`, compiletest auxiliary build, nightly feature gating, stderr diagnostic matching through inline annotations.

## Risks
Key maintenance risks: diagnostic wording and span churn can require fixture updates; attribute parser and validation changes can affect both acceptance and error recovery.

## Test/Build Signals
Signals visible from the source: 49 source lines; 0 `async` tokens; 0 `.await` tokens; 5 attribute lines; 16 inline diagnostic markers.
