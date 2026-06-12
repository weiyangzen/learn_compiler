# Research: sources/rust-clippy/tests/ui/from_over_into.rs

## Purpose
This UI test exercises `clippy::from_over_into`, `clippy::msrv` coverage for from over into scenarios. The crate-level attributes define the expected lint surface directly in the source.

## Important APIs/Data Structures
- Lint targets: clippy::from_over_into, clippy::msrv
- Functions: into, from, msrv_1_40, msrv_1_41, issue_12138, issue_112502, issue_16823, main
- Structs: StringWrapper, SelfType, X, SelfKeywords, ExplicitPaths, A, PathInExpansion, FromOverInto, Hello, MyInt
- Impl blocks: Into<StringWrapper> for String, Into<SelfType> for String, X, Into<SelfKeywords> for X, core::convert::Into<bool> for crate::ExplicitPaths, From<String> for A, Into<String> for PathInExpansion, Into<FromOverInto<T>> for Vec<T>
- API families used: collection APIs, conversion traits/APIs, numeric casts/arithmetic, path/io APIs

## Control Flow
- Entry/driver functions include issue_12138, issue_112502, issue_16823, main, which group positive and negative lint examples.
- Loops or iterator chains provide the main behavioral path used by the lint under test.

## Dependencies
- Crate attributes: #![feature(type_alias_impl_trait)]; #![warn(clippy::from_over_into)]; #![allow(non_local_definitions)]; #![allow(unused)]

## Integration Points
- Located under `sources/rust-clippy/tests/ui`, so it integrates as a Clippy UI/compiletest fixture whose diagnostics are compared against checked expectations.
- The active lint configuration is encoded in-source with clippy::from_over_into, clippy::msrv, allowing the harness to run the focused scenario without external setup.

## Risks
- MSRV annotations or helper functions make suggestion availability version-dependent.

## Test/Build Signals
- Source size: 139 lines, 2490 bytes.
- Lint levels are declared with crate attributes, including #![feature(type_alias_impl_trait)]; #![warn(clippy::from_over_into)]; #![allow(non_local_definitions)]; #![allow(unused)].
- Inline comments mark expected behavior, including: this should throw an error; no lint, From<Foo> for String would conflict with the blanket impl above.
- No broader project files were inspected for this report; conclusions are limited to the listed source file.
