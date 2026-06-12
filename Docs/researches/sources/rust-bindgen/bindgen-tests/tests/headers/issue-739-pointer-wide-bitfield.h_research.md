# Research: sources/rust-bindgen/bindgen-tests/tests/headers/issue-739-pointer-wide-bitfield.h

## Purpose
This c header is a bindgen regression fixture for bitfield layout, accessors, and enum-backed fields. It is intentionally compact (9 lines) so bindgen output changes can be attributed to this specific construct rather than to a broad header surface.

## Important APIs/Data Structures
The important declarations are record/enum/union names: `Foo`; variables/constants: `POINTER_WIDTH`. Direct preprocessor macros include `POINTER_WIDTH`. Fixture bindgen flags are `--raw-line '#![cfg(not(target_os="windows"))]'`. Feature cues present in the source: arrays and pointer depth, macros/constants, Rust trait derivation controls, bitfields.

## Control Flow
There is no runtime algorithm here. The file is parsed as a standalone bindgen input, clang builds the declaration graph, and bindgen then decides which Rust items, layouts, constants, methods, or trait impls should be emitted. The embedded `bindgen-flags` comment drives the harness through a specific option path before code generation. 

## Dependencies
The file is mostly self-contained and avoids external includes. Local `#define` directives are part of the test dependency surface because bindgen may translate or evaluate them. Its primary external dependency is the bindgen test harness invoking clang with the language mode implied by the extension and flags.

## Integration Points
The report target maps one-to-one with `sources/rust-bindgen/bindgen-tests/tests/headers/issue-739-pointer-wide-bitfield.h` under `bindgen-tests/tests`. The generated bindings are compared by the surrounding test suite against expectations for allowlists, blocklists, layout tests, derive decisions, naming, or codegen stability depending on the fixture name. The filename also records that this is a reduced regression case for a previously reported bindgen issue.

## Risks
Bitfield size, offset, and accessor generation can vary with target ABI and packing rules.

## Test/Build Signals
A successful signal is that bindgen can parse the file and generate Rust without panic or unsupported-type fallout. The adjacent bindgen test harness supplies compile, layout, trait, naming, and snapshot-style assertions; this header itself contains no standalone executable test. The `bindgen-flags` directive is an inline build signal consumed by the fixture runner.
