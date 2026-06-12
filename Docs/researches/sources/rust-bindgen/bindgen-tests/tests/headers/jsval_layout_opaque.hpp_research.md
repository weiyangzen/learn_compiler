# Research: sources/rust-bindgen/bindgen-tests/tests/headers/jsval_layout_opaque.hpp

## Purpose
This c++ header is a bindgen regression fixture for layout, alignment, and packing validation. It is intentionally compact (425 lines) so bindgen output changes can be attributed to this specific construct rather than to a broad header surface.

## Important APIs/Data Structures
The important declarations are record/enum/union names: `id`, `support`, `JSWhyMagic`, `jsval_layout`, `Value`; typedefs: `uint8_t`, `int32_t`, `uint32_t`, `uint64_t`, `size_t`, `uintptr_t`, `JSValueType`, `JSValueTag`, `JSValueShiftedTag`; variables/constants: `uint8_t`, `int32_t`, `uint32_t`, `uint64_t`, `size_t`, `uintptr_t`, `JSValueType`, `JSValueTag`, `JSValueShiftedTag`, `asBits`, `i32`, `u32`. Direct preprocessor macros include `JS_PUNBOX64`, `JSVAL_ALIGNMENT`, `JSVAL_TAG_SHIFT`, `JS_ENUM_HEADER`, `JS_ENUM_FOOTER`, `JSVAL_TYPE_DOUBLE`, `JSVAL_TYPE_INT32`, `JSVAL_TYPE_UNDEFINED`, `JSVAL_TYPE_BOOLEAN`, `JSVAL_TYPE_MAGIC`, `JSVAL_TYPE_STRING`, `JSVAL_TYPE_SYMBOL`. Fixture bindgen flags are `--with-derive-hash --with-derive-partialeq --with-derive-eq --rustified-enum ".*"`, `-- -std=c++11`. Feature cues present in the source: attributes, arrays and pointer depth, macros/constants, Rust trait derivation controls, bitfields.

## Control Flow
There is no runtime algorithm here. The file is parsed as a standalone bindgen input, clang builds the declaration graph, and bindgen then decides which Rust items, layouts, constants, methods, or trait impls should be emitted. The embedded `bindgen-flags` comment drives the harness through a specific option path before code generation. 

## Dependencies
The file is mostly self-contained and avoids external includes. Local `#define` directives are part of the test dependency surface because bindgen may translate or evaluate them. Its primary external dependency is the bindgen test harness invoking clang with the language mode implied by the extension and flags.

## Integration Points
The report target maps one-to-one with `sources/rust-bindgen/bindgen-tests/tests/headers/jsval_layout_opaque.hpp` under `bindgen-tests/tests`. The generated bindings are compared by the surrounding test suite against expectations for allowlists, blocklists, layout tests, derive decisions, naming, or codegen stability depending on the fixture name.

## Risks
Bitfield size, offset, and accessor generation can vary with target ABI and packing rules. Attribute support depends on clang parsing and bindgen's attribute-detection policy.

## Test/Build Signals
A successful signal is that bindgen can parse the file and generate Rust without panic or unsupported-type fallout. The adjacent bindgen test harness supplies compile, layout, trait, naming, and snapshot-style assertions; this header itself contains no standalone executable test. The `bindgen-flags` directive is an inline build signal consumed by the fixture runner.
