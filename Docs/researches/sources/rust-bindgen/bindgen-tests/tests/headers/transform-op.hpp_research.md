# Research: sources/rust-bindgen/bindgen-tests/tests/headers/transform-op.hpp

## Purpose
This c++ header is a bindgen regression fixture for bindgen frontend coverage for a focused C/C++ construct. It is intentionally compact (75 lines) so bindgen output changes can be attributed to this specific construct rather than to a broad header surface.

## Important APIs/Data Structures
The important declarations are record/enum/union names: `StylePoint`, `StyleFoo`, `class`, `Foo_Body`, `Bar_Body`, `Baz_Body`, `StyleBar`, `StyleBar1_Body`, `StyleBar2_Body`, `StyleBar3_Body`; typedefs: `uint8_t`, `int32_t`; variables/constants: `uint8_t`, `int32_t`, `x`, `y`, `tag`, `z`, `_0`, `foo`, `bar`, `baz`, `bar1`, `bar2`. Fixture bindgen flags are `-- -std=c++11`. Feature cues present in the source: templates, Rust trait derivation controls.

## Control Flow
There is no runtime algorithm here. The file is parsed as a standalone bindgen input, clang builds the declaration graph, and bindgen then decides which Rust items, layouts, constants, methods, or trait impls should be emitted. The embedded `bindgen-flags` comment drives the harness through a specific option path before code generation. Name lookup and linkage are part of the control path because clang must resolve scopes before bindgen translates items.

## Dependencies
The file is mostly self-contained and avoids external includes. Its primary external dependency is the bindgen test harness invoking clang with the language mode implied by the extension and flags.

## Integration Points
The report target maps one-to-one with `sources/rust-bindgen/bindgen-tests/tests/headers/transform-op.hpp` under `bindgen-tests/tests`. The generated bindings are compared by the surrounding test suite against expectations for allowlists, blocklists, layout tests, derive decisions, naming, or codegen stability depending on the fixture name.

## Risks
Template fixtures are sensitive to instantiation and canonical type changes. Bitfield size, offset, and accessor generation can vary with target ABI and packing rules.

## Test/Build Signals
A successful signal is that bindgen can parse the file and generate Rust without panic or unsupported-type fallout. The adjacent bindgen test harness supplies compile, layout, trait, naming, and snapshot-style assertions; this header itself contains no standalone executable test. The `bindgen-flags` directive is an inline build signal consumed by the fixture runner.
