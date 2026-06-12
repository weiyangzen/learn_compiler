# Research: sources/rust-bindgen/bindgen-tests/tests/headers/void_typedef.h

## Purpose
This c header is a bindgen regression fixture for bindgen frontend coverage for a focused C/C++ construct. It is intentionally compact (9 lines) so bindgen output changes can be attributed to this specific construct rather than to a broad header surface.

## Important APIs/Data Structures
The important declarations are typedefs: `VOID`, `ALSO_VOID`; functions/methods: `this_api_returns_nothing`, `this_api_also_returns_nothing`, `this_other_api_also_returns_nothing`; variables/constants: `VOID`, `ALSO_VOID`. Feature cues present in the source: Rust trait derivation controls.

## Control Flow
There is no runtime algorithm here. The file is parsed as a standalone bindgen input, clang builds the declaration graph, and bindgen then decides which Rust items, layouts, constants, methods, or trait impls should be emitted. 

## Dependencies
The file is mostly self-contained and avoids external includes. Its primary external dependency is the bindgen test harness invoking clang with the language mode implied by the extension and flags.

## Integration Points
The report target maps one-to-one with `sources/rust-bindgen/bindgen-tests/tests/headers/void_typedef.h` under `bindgen-tests/tests`. The generated bindings are compared by the surrounding test suite against expectations for allowlists, blocklists, layout tests, derive decisions, naming, or codegen stability depending on the fixture name.

## Risks
The main risk is that the fixture is small enough that a seemingly harmless declaration edit changes the exact bindgen behavior under test.

## Test/Build Signals
A successful signal is that bindgen can parse the file and generate Rust without panic or unsupported-type fallout. The adjacent bindgen test harness supplies compile, layout, trait, naming, and snapshot-style assertions; this header itself contains no standalone executable test.
