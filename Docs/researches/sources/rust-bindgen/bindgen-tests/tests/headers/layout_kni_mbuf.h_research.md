# Research: sources/rust-bindgen/bindgen-tests/tests/headers/layout_kni_mbuf.h

## Purpose
This c header is a bindgen regression fixture for layout, alignment, and packing validation. It is intentionally compact (31 lines) so bindgen output changes can be attributed to this specific construct rather than to a broad header surface.

## Important APIs/Data Structures
The important declarations are record/enum/union names: `rte_kni_mbuf`; typedefs: `uint8_t`, `uint16_t`, `uint32_t`, `uint64_t`; functions/methods: `__attribute__`; variables/constants: `uint8_t`, `uint16_t`, `uint32_t`, `uint64_t`, `buf_physaddr`, `pad0`, `data_off`, `pad1`, `nb_segs`, `pad4`, `ol_flags`, `pad2`. Direct preprocessor macros include `RTE_CACHE_LINE_MIN_SIZE`, `RTE_CACHE_LINE_SIZE`. Feature cues present in the source: attributes, arrays and pointer depth, macros/constants, Rust trait derivation controls.

## Control Flow
There is no runtime algorithm here. The file is parsed as a standalone bindgen input, clang builds the declaration graph, and bindgen then decides which Rust items, layouts, constants, methods, or trait impls should be emitted. 

## Dependencies
The file is mostly self-contained and avoids external includes. Local `#define` directives are part of the test dependency surface because bindgen may translate or evaluate them. Its primary external dependency is the bindgen test harness invoking clang with the language mode implied by the extension and flags.

## Integration Points
The report target maps one-to-one with `sources/rust-bindgen/bindgen-tests/tests/headers/layout_kni_mbuf.h` under `bindgen-tests/tests`. The generated bindings are compared by the surrounding test suite against expectations for allowlists, blocklists, layout tests, derive decisions, naming, or codegen stability depending on the fixture name.

## Risks
Bitfield size, offset, and accessor generation can vary with target ABI and packing rules. Attribute support depends on clang parsing and bindgen's attribute-detection policy.

## Test/Build Signals
A successful signal is that bindgen can parse the file and generate Rust without panic or unsupported-type fallout. The adjacent bindgen test harness supplies compile, layout, trait, naming, and snapshot-style assertions; this header itself contains no standalone executable test.
