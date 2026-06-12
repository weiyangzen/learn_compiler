# Research: sources/rust-clippy/tests/ui/implicit_hasher.rs

## Purpose
This UI test exercises `clippy::implicit_hasher` coverage for implicit hasher scenarios. Compiletest directives in the file further constrain how the test is built or compared.

## Important APIs/Data Structures
- Lint targets: clippy::implicit_hasher
- Functions: make, map, set, bar, f, election_vote, main
- Traits: Foo
- Impl blocks: Foo<i8> for HashMap<K, V>, Foo<i8> for (HashMap<K, V>,), Foo<i16> for HashMap<String, String>, Foo<i32> for HashMap<K, V, S>, Foo<i64> for HashMap<String, String, S>, Foo<i8> for HashSet<T>, Foo<i16> for HashSet<String>, Foo<i32> for HashSet<T, S>
- Macros: times_ten
- API families used: collection APIs, numeric casts/arithmetic, synchronization/futures, macros

## Control Flow
- Entry/driver functions include main, which group positive and negative lint examples.
- Macro definitions/invocations exercise expansion boundaries and ensure diagnostics respect generated spans.
- Loops or iterator chains provide the main behavioral path used by the lint under test.
- Async functions create futures whose captures and yield points are analyzed at compile time.

## Dependencies
- Crate attributes: #![deny(clippy::implicit_hasher)]
- Imports: std::cmp::Eq; std::collections::{HashMap, HashSet}; std::hash::{BuildHasher, Hash}; super::*
- Compiletest directives: aux-build:proc_macros.rs
- Uses explicit `extern crate` declarations for auxiliary or constrained-runtime setup.

## Integration Points
- Located under `sources/rust-clippy/tests/ui`, so it integrates as a Clippy UI/compiletest fixture whose diagnostics are compared against checked expectations.
- The active lint configuration is encoded in-source with clippy::implicit_hasher, allowing the harness to run the focused scenario without external setup.
- It also integrates with proc-macro span fixtures referenced directly by the source.
- Module declarations such as gen_, test_macro, issue16128 define local integration boundaries for item ordering and name resolution.

## Risks
- Macro expansion and span hygiene are part of the expected behavior; diagnostics should avoid inappropriate machine suggestions inside generated code.
- Async desugaring can move captured values across yield points, making Send-ness and lifetime diagnostics sensitive.

## Test/Build Signals
- Source size: 135 lines, 3489 bytes.
- File-level `//@` directives specify compile flags, revisions, aux crates, or normalization signals: aux-build:proc_macros.rs.
- Lint levels are declared with crate attributes, including #![deny(clippy::implicit_hasher)].
- Inline comments mark expected behavior, including: OK, don't suggest to modify these; and should not cause an ICE.
- No broader project files were inspected for this report; conclusions are limited to the listed source file.
