# Research: sources/rust-bindgen/bindgen-tests/tests/headers/redundant-packed-and-align.h

## Purpose
This c header is a bindgen regression fixture for layout, alignment, and packing validation. It is intentionally compact (42 lines) so bindgen output changes can be attributed to this specific construct rather than to a broad header surface.

## Important APIs/Data Structures
The important declarations are record/enum/union names: `redundant_packed`, `redundant_packed_bitfield`, `redundant_packed_union`, `inner`, `outer_redundant_packed`, `redundant_pragma_packed`; typedefs: `uint8_t`, `uint16_t`, `uint32_t`, `uint64_t`; variables/constants: `uint8_t`, `uint16_t`, `uint32_t`, `uint64_t`, `a`, `b`, `c`. Feature cues present in the source: attributes, arrays and pointer depth, Rust trait derivation controls, bitfields.

## Control Flow
There is no runtime algorithm here. The file is parsed as a standalone bindgen input, clang builds the declaration graph, and bindgen then decides which Rust items, layouts, constants, methods, or trait impls should be emitted. 

## Dependencies
The file is mostly self-contained and avoids external includes. Its primary external dependency is the bindgen test harness invoking clang with the language mode implied by the extension and flags.

## Integration Points
The report target maps one-to-one with `sources/rust-bindgen/bindgen-tests/tests/headers/redundant-packed-and-align.h` under `bindgen-tests/tests`. The generated bindings are compared by the surrounding test suite against expectations for allowlists, blocklists, layout tests, derive decisions, naming, or codegen stability depending on the fixture name.

## Risks
Bitfield size, offset, and accessor generation can vary with target ABI and packing rules. Attribute support depends on clang parsing and bindgen's attribute-detection policy.

## Test/Build Signals
A successful signal is that bindgen can parse the file and generate Rust without panic or unsupported-type fallout. The adjacent bindgen test harness supplies compile, layout, trait, naming, and snapshot-style assertions; this header itself contains no standalone executable test.
