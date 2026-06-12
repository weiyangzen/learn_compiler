# Research: sources/rust-bindgen/bindgen-tests/tests/headers/typedef-pointer-overlap.h

## Purpose
This c header is a bindgen regression fixture for bindgen frontend coverage for a focused C/C++ construct. It is intentionally compact (30 lines) so bindgen output changes can be attributed to this specific construct rather than to a broad header surface.

## Important APIs/Data Structures
The important declarations are record/enum/union names: `foo`, `bar`, `cat`, `mad`, `baz`; typedefs: `baz`; functions/methods: `takes_foo_ptr`, `takes_foo_struct`, `takes_bar_ptr`, `takes_bar_struct`, `takes_baz_ptr`, `takes_baz_struct`, `takes_cat_ptr`, `takes_cat_union`, `takes_mad_ptr`, `takes_mad_enum`; variables/constants: `inner`, `standard_issue`. Feature cues present in the source: arrays and pointer depth, macros/constants, Rust trait derivation controls.

## Control Flow
There is no runtime algorithm here. The file is parsed as a standalone bindgen input, clang builds the declaration graph, and bindgen then decides which Rust items, layouts, constants, methods, or trait impls should be emitted. 

## Dependencies
The file is mostly self-contained and avoids external includes. Its primary external dependency is the bindgen test harness invoking clang with the language mode implied by the extension and flags.

## Integration Points
The report target maps one-to-one with `sources/rust-bindgen/bindgen-tests/tests/headers/typedef-pointer-overlap.h` under `bindgen-tests/tests`. The generated bindings are compared by the surrounding test suite against expectations for allowlists, blocklists, layout tests, derive decisions, naming, or codegen stability depending on the fixture name.

## Risks
The main risk is that the fixture is small enough that a seemingly harmless declaration edit changes the exact bindgen behavior under test.

## Test/Build Signals
A successful signal is that bindgen can parse the file and generate Rust without panic or unsupported-type fallout. The adjacent bindgen test harness supplies compile, layout, trait, naming, and snapshot-style assertions; this header itself contains no standalone executable test.
