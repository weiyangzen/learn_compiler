# Research: sources/rust-bindgen/bindgen-tests/tests/headers/infinite-macro.hpp

## Purpose
This c++ header is a bindgen regression fixture for constant and macro translation. It is intentionally compact (7 lines) so bindgen output changes can be attributed to this specific construct rather than to a broad header surface.

## Important APIs/Data Structures
The important declarations are variables/constants: `F32_INFINITY`, `F32_NEG_INFINITY`, `F32_NAN`. Direct preprocessor macros include `INFINITY`, `NEG_INFINITY`, `NAN`. Feature cues present in the source: macros/constants, Rust trait derivation controls.

## Control Flow
There is no runtime algorithm here. The file is parsed as a standalone bindgen input, clang builds the declaration graph, and bindgen then decides which Rust items, layouts, constants, methods, or trait impls should be emitted. 

## Dependencies
The file is mostly self-contained and avoids external includes. Local `#define` directives are part of the test dependency surface because bindgen may translate or evaluate them. Its primary external dependency is the bindgen test harness invoking clang with the language mode implied by the extension and flags.

## Integration Points
The report target maps one-to-one with `sources/rust-bindgen/bindgen-tests/tests/headers/infinite-macro.hpp` under `bindgen-tests/tests`. The generated bindings are compared by the surrounding test suite against expectations for allowlists, blocklists, layout tests, derive decisions, naming, or codegen stability depending on the fixture name.

## Risks
The main risk is that the fixture is small enough that a seemingly harmless declaration edit changes the exact bindgen behavior under test.

## Test/Build Signals
A successful signal is that bindgen can parse the file and generate Rust without panic or unsupported-type fallout. The adjacent bindgen test harness supplies compile, layout, trait, naming, and snapshot-style assertions; this header itself contains no standalone executable test.
