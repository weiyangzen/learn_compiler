# Research: sources/rust/tests/ui/privacy/effective_visibilities.rs

## Purpose
This privacy and visibility UI test exercises visibility enforcement. It is a compiletest input whose source-level annotations define the expected compiler behavior for `sources/rust/tests/ui/privacy/effective_visibilities.rs`.

## Important APIs/Data Structures
- Local declarations: `function foo`, `function main`, `struct PrivStruct`, `struct ReachableStruct`, `enum Enum`, `union PubUnion`, `trait PubTrait`, `const A`, `const HalfPublicImport`, `type alias B`, `type alias HalfPublicImport`, `module outer`, `module inner1`, `module half_public_import`, `macro none_macro`, `macro public_macro`.
- Crate attributes/features: `#![feature(rustc_attrs)]`.

## Control Flow
- Execution or type-checking enters through `foo`, `main`, with compiletest validating diagnostics around annotated statements.
- The body contains 2 pattern alternations, which are the main points where the compiler path under test is exercised.
- Inline `//~` annotations attach expected errors, warnings, or notes to the adjacent control-flow or item definitions.

## Dependencies
- No nonlocal project dependency is required beyond the Rust UI compiletest harness, the standard/core library items named in the file, and any crate attributes in the source.

## Integration Points
- Connects to name resolution, effective visibility computation, private-in-public checks, reexports, constructor privacy, and cross-crate metadata loading.

## Risks
- Because this is a privacy and visibility UI test, small compiler changes can regress it by changing diagnostic spans, wording, or whether an annotated case is accepted.
- Visibility changes risk leaking private items across modules/crates or rejecting public APIs whose private components are intentionally allowed in context.

## Test/Build Signals
- No explicit compiletest directive was found; default UI-test compilation and checked output are the primary signal.
- Found 24 inline expected diagnostic marker(s); these are the strongest pass/fail signals for this file.
- Targeted validation command: `./x.py test sources/rust/tests/ui/privacy/effective_visibilities.rs` (or the corresponding UI-test shard in the Rust test harness).
