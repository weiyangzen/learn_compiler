# Research: sources/rust-bindgen/bindgen-tests/tests/headers/core_ffi_c.h

## Purpose
This c header is a bindgen regression fixture for bindgen frontend coverage for a focused C/C++ construct. It is intentionally compact (14 lines) so bindgen output changes can be attributed to this specific construct rather than to a broad header surface.

## Important APIs/Data Structures
The important declarations are typedefs: `c_char`, `c_double`, `c_float`, `c_int`, `c_long`, `c_longlong`, `c_schar`, `c_short`, `c_uchar`, `c_uint`, `c_ulong`, `c_ulonglong`; variables/constants: `c_char`, `c_double`, `c_float`, `c_int`, `c_long`, `c_longlong`, `c_schar`, `c_short`, `c_uchar`, `c_uint`, `c_ulong`, `c_ulonglong`. Fixture bindgen flags are `--use-core --rust-target 1.64 --no-convert-floats`. Feature cues present in the source: Rust trait derivation controls.

## Control Flow
There is no runtime algorithm here. The file is parsed as a standalone bindgen input, clang builds the declaration graph, and bindgen then decides which Rust items, layouts, constants, methods, or trait impls should be emitted. The embedded `bindgen-flags` comment drives the harness through a specific option path before code generation. 

## Dependencies
The file is mostly self-contained and avoids external includes. Its primary external dependency is the bindgen test harness invoking clang with the language mode implied by the extension and flags.

## Integration Points
The report target maps one-to-one with `sources/rust-bindgen/bindgen-tests/tests/headers/core_ffi_c.h` under `bindgen-tests/tests`. The generated bindings are compared by the surrounding test suite against expectations for allowlists, blocklists, layout tests, derive decisions, naming, or codegen stability depending on the fixture name.

## Risks
Bitfield size, offset, and accessor generation can vary with target ABI and packing rules.

## Test/Build Signals
A successful signal is that bindgen can parse the file and generate Rust without panic or unsupported-type fallout. The adjacent bindgen test harness supplies compile, layout, trait, naming, and snapshot-style assertions; this header itself contains no standalone executable test. The `bindgen-flags` directive is an inline build signal consumed by the fixture runner.
