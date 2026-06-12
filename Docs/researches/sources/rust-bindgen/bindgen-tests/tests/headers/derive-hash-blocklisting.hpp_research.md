# Research: sources/rust-bindgen/bindgen-tests/tests/headers/derive-hash-blocklisting.hpp

## Purpose
This c++ header is a bindgen regression fixture for blocklist filtering and dependency suppression. It is intentionally compact (17 lines) so bindgen output changes can be attributed to this specific construct rather than to a broad header surface.

## Important APIs/Data Structures
The important declarations are record/enum/union names: `T`, `Blocklisted`, `AllowlistedOne`, `AllowlistedTwo`; variables/constants: `t`, `a`, `b`. Fixture bindgen flags are `--with-derive-hash --with-derive-partialord --with-derive-ord --with-derive-partialeq --with-derive-eq --allowlist-type 'Allowlisted.*' --blocklist-type Blocklisted --raw-line "#[repr(C)] #[derive(Debug, Hash, Copy, Clone, PartialEq, Eq)] pub struct Blocklisted<T> {t: T, pub _phantom_0: ::std::marker::PhantomData<::std::cell::UnsafeCell<T>> }"`. Feature cues present in the source: templates, Rust trait derivation controls.

## Control Flow
There is no runtime algorithm here. The file is parsed as a standalone bindgen input, clang builds the declaration graph, and bindgen then decides which Rust items, layouts, constants, methods, or trait impls should be emitted. The embedded `bindgen-flags` comment drives the harness through a specific option path before code generation. Name lookup and linkage are part of the control path because clang must resolve scopes before bindgen translates items.

## Dependencies
The file is mostly self-contained and avoids external includes. Its primary external dependency is the bindgen test harness invoking clang with the language mode implied by the extension and flags.

## Integration Points
The report target maps one-to-one with `sources/rust-bindgen/bindgen-tests/tests/headers/derive-hash-blocklisting.hpp` under `bindgen-tests/tests`. The generated bindings are compared by the surrounding test suite against expectations for allowlists, blocklists, layout tests, derive decisions, naming, or codegen stability depending on the fixture name.

## Risks
Template fixtures are sensitive to instantiation and canonical type changes. Bitfield size, offset, and accessor generation can vary with target ABI and packing rules. Filtering tests can fail either because the named item changed or because referenced dependencies are pulled in differently.

## Test/Build Signals
A successful signal is that bindgen can parse the file and generate Rust without panic or unsupported-type fallout. The adjacent bindgen test harness supplies compile, layout, trait, naming, and snapshot-style assertions; this header itself contains no standalone executable test. The `bindgen-flags` directive is an inline build signal consumed by the fixture runner.
