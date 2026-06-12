# Research: sources/rust-bindgen/bindgen-tests/tests/headers/namespace.hpp

## Purpose
This c++ header is a bindgen regression fixture for bindgen frontend coverage for a focused C/C++ construct. It is intentionally compact (51 lines) so bindgen output changes can be attributed to this specific construct rather than to a broad header surface.

## Important APIs/Data Structures
The important declarations are record/enum/union names: `A`, `C`, `D`; typedefs: `whatever_int_t`; functions/methods: `top_level`, `in_whatever`, `heh`, `foo`, `barr`, `bar`; variables/constants: `whatever_int_t`, `b`, `m_c`, `m_c_ptr`, `m_c_arr`. Direct preprocessor macros include `NAMESPACE`. Fixture bindgen flags are `--enable-cxx-namespaces --module-raw-line root::whatever 'pub type whatever_other_thing_t = whatever_int_t;'`. Feature cues present in the source: C++ namespaces, templates, inheritance/vtables, arrays and pointer depth, macros/constants, Rust trait derivation controls.

## Control Flow
There is no runtime algorithm here. The file is parsed as a standalone bindgen input, clang builds the declaration graph, and bindgen then decides which Rust items, layouts, constants, methods, or trait impls should be emitted. The embedded `bindgen-flags` comment drives the harness through a specific option path before code generation. Name lookup and linkage are part of the control path because clang must resolve scopes before bindgen translates items.

## Dependencies
Direct includes are `"namespace/nsbegin.h"`, `"namespace/nsend.h"`. Local `#define` directives are part of the test dependency surface because bindgen may translate or evaluate them. Its primary external dependency is the bindgen test harness invoking clang with the language mode implied by the extension and flags.

## Integration Points
The report target maps one-to-one with `sources/rust-bindgen/bindgen-tests/tests/headers/namespace.hpp` under `bindgen-tests/tests`. The generated bindings are compared by the surrounding test suite against expectations for allowlists, blocklists, layout tests, derive decisions, naming, or codegen stability depending on the fixture name.

## Risks
Changing include paths or included definitions can alter the clang AST and invalidate the narrow regression signal. Template fixtures are sensitive to instantiation and canonical type changes. Bitfield size, offset, and accessor generation can vary with target ABI and packing rules.

## Test/Build Signals
A successful signal is that bindgen can parse the file and generate Rust without panic or unsupported-type fallout. The adjacent bindgen test harness supplies compile, layout, trait, naming, and snapshot-style assertions; this header itself contains no standalone executable test. The `bindgen-flags` directive is an inline build signal consumed by the fixture runner. Header include resolution is part of the build signal for this case.
