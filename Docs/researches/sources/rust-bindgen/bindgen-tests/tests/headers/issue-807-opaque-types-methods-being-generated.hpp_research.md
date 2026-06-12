# Research: sources/rust-bindgen/bindgen-tests/tests/headers/issue-807-opaque-types-methods-being-generated.hpp

## Purpose
This c++ header is a bindgen regression fixture for bindgen frontend coverage for a focused C/C++ construct. It is intentionally compact (36 lines) so bindgen output changes can be attributed to this specific construct rather than to a broad header surface.

## Important APIs/Data Structures
The important declarations are record/enum/union names: `Pupper`, `Doggo`, `SuchWow`, `NoBindingsShouldBeGeneratedForMe1`, `NoBindingsShouldBeGeneratedForMe2`, `Opaque`, `Allowlisted`; functions/methods: `eleven_out_of_ten`; variables/constants: `field`, `MAJESTIC_AF`, `some_member`. Fixture bindgen flags are `--allowlist-type Allowlisted --opaque-type Opaque --with-derive-hash --with-derive-partialeq --with-derive-eq -- -std=c++11`. Feature cues present in the source: inheritance/vtables, Rust trait derivation controls.

## Control Flow
There is no runtime algorithm here. The file is parsed as a standalone bindgen input, clang builds the declaration graph, and bindgen then decides which Rust items, layouts, constants, methods, or trait impls should be emitted. The embedded `bindgen-flags` comment drives the harness through a specific option path before code generation. 

## Dependencies
The file is mostly self-contained and avoids external includes. Its primary external dependency is the bindgen test harness invoking clang with the language mode implied by the extension and flags.

## Integration Points
The report target maps one-to-one with `sources/rust-bindgen/bindgen-tests/tests/headers/issue-807-opaque-types-methods-being-generated.hpp` under `bindgen-tests/tests`. The generated bindings are compared by the surrounding test suite against expectations for allowlists, blocklists, layout tests, derive decisions, naming, or codegen stability depending on the fixture name. The filename also records that this is a reduced regression case for a previously reported bindgen issue.

## Risks
Bitfield size, offset, and accessor generation can vary with target ABI and packing rules.

## Test/Build Signals
A successful signal is that bindgen can parse the file and generate Rust without panic or unsupported-type fallout. The adjacent bindgen test harness supplies compile, layout, trait, naming, and snapshot-style assertions; this header itself contains no standalone executable test. The `bindgen-flags` directive is an inline build signal consumed by the fixture runner.
