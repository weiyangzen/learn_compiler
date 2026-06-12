# Research: sources/rust-bindgen/bindgen-tests/tests/headers/class.hpp

## Purpose
This c++ header is a bindgen regression fixture for record layout and C++ class modeling. It is intentionally compact (74 lines) so bindgen output changes can be attributed to this specific construct rather than to a broad header surface.

## Important APIs/Data Structures
The important declarations are record/enum/union names: `C`, `C_with_zero_length_array`, `C_with_zero_length_array_2`, `C_with_incomplete_array`, `C_with_incomplete_array_2`, `C_with_zero_length_array_and_incomplete_array`, `C_with_zero_length_array_and_incomplete_array_2`, `WithDtor`, `IncompleteArrayNonCopiable`, `Union`, `WithUnion`, `RealAbstractionWithTonsOfMethods`; functions/methods: `foo`, `bar`, `sta`; variables/constants: `a`, `big_array`, `zero_length_array`, `incomplete_array`, `b`, `whatever`, `d`, `i`, `data`. Fixture bindgen flags are `--with-derive-hash --with-derive-partialeq --with-derive-eq --with-derive-partialord --with-derive-ord`. Feature cues present in the source: arrays and pointer depth, Rust trait derivation controls.

## Control Flow
There is no runtime algorithm here. The file is parsed as a standalone bindgen input, clang builds the declaration graph, and bindgen then decides which Rust items, layouts, constants, methods, or trait impls should be emitted. The embedded `bindgen-flags` comment drives the harness through a specific option path before code generation. 

## Dependencies
The file is mostly self-contained and avoids external includes. Its primary external dependency is the bindgen test harness invoking clang with the language mode implied by the extension and flags.

## Integration Points
The report target maps one-to-one with `sources/rust-bindgen/bindgen-tests/tests/headers/class.hpp` under `bindgen-tests/tests`. The generated bindings are compared by the surrounding test suite against expectations for allowlists, blocklists, layout tests, derive decisions, naming, or codegen stability depending on the fixture name.

## Risks
Bitfield size, offset, and accessor generation can vary with target ABI and packing rules.

## Test/Build Signals
A successful signal is that bindgen can parse the file and generate Rust without panic or unsupported-type fallout. The adjacent bindgen test harness supplies compile, layout, trait, naming, and snapshot-style assertions; this header itself contains no standalone executable test. The `bindgen-flags` directive is an inline build signal consumed by the fixture runner.
