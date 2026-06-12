# Research: sources/rust-bindgen/bindgen-tests/tests/parse_callbacks/item_discovery_callback/mod.rs

## Purpose
This Rust source supports bindgen parse callback behavior in the bindgen test suite. It contains 586 lines and operates on the Rust side of the fixture harness rather than defining a C/C++ input header.

## Important APIs/Data Structures
Imports include `std::cell::RefCell`, `std::collections::HashMap`, `std::rc::Rc`, `regex::Regex`, `bindgen::callbacks::{
    DiscoveredItem, DiscoveredItemId, ParseCallbacks, SourceLocation,
}`, `bindgen::Builder`. Primary structs are `ItemDiscovery`, `DiscoveredInformation`, `ItemExpectations`. Functions include `new_item_found`, `new`, `test_item_discovery_callback`, `test_item_discovery_callback_c`, `test_item_discovery_callback_cpp`, `compare_item_caches`, `compare_item_info`, `compare_names`, `compare_struct_info`, `compare_union_info`, `compare_enum_info`, `compare_alias_info`, `compare_function_info`, `compare_method_info`. Test entry points include `test_item_discovery_callback_c`, `test_item_discovery_callback_cpp`. Important impl blocks include `ParseCallbacks for ItemDiscovery`.

## Control Flow
Control starts in the test functions or public helpers, configures bindgen or quickcheck state, and then validates generated behavior. Bindgen `Builder` instances are configured with headers, parse callbacks, and generation options before assertions compare callback output. Pattern matching dispatches over callback names, discovered item kinds, declaration variants, or CLI options.

## Dependencies
Rust dependencies visible in this file are `std::cell::RefCell`, `std::collections::HashMap`, `std::rc::Rc`, `regex::Regex`, `bindgen::callbacks::{
    DiscoveredItem, DiscoveredItemId, ParseCallbacks, SourceLocation,
}`, `bindgen::Builder`. It depends on bindgen's public builder and callback APIs. Regex matching is used for flexible assertions over generated or discovered names.

## Integration Points
`sources/rust-bindgen/bindgen-tests/tests/parse_callbacks/item_discovery_callback/mod.rs` is compiled as part of bindgen's Rust test support. It integrates by either registering parse callbacks with bindgen, generating synthetic C headers, or exposing a command-line/test entry point for the quickchecking harness.

## Risks
Source-location expectations are brittle because line, column, and byte offsets change when fixture headers are edited. Discovered item IDs are partly allocator/order dependent, so tests must compare semantic item information carefully. The test code intentionally panics on unexpected callback names or generation failures, which is useful for tests but not reusable library behavior.

## Test/Build Signals
Inline Rust tests provide direct signals: `test_item_discovery_callback_c`, `test_item_discovery_callback_cpp`. Successful `Builder::generate()` calls confirm that bindgen accepts the fixture headers and callbacks.
