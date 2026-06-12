# Research: sources/rust/tests/run-make/native-link-modifier-whole-archive/c_static_lib_with_constructor.cpp

## Purpose

`sources/rust/tests/run-make/native-link-modifier-whole-archive/c_static_lib_with_constructor.cpp` is a native C/C++ fixture used by the `native-link-modifier-whole-archive` run-make case, a native-library linking modifier test for native link modifier whole archive. It supplies native declarations, exported C/C++ symbols, or platform behavior that Rust code links against or calls through FFI.

## Important APIs/Data Structures

- Headers: `cstdio`.

## Control Flow

The native file is compiled into an object or archive and participates through linker symbol resolution rather than through standalone execution.

## Dependencies

- C/C++ headers: `cstdio`.
- Local same-test siblings include `directly_linked.rs`, `directly_linked_test_minus_whole_archive.rs`, `directly_linked_test_plus_whole_archive.rs`, `indirectly_linked.rs`, `indirectly_linked_via_attr.rs`, `native_lib_in_src.rs`, `rlib_with_cmdline_native_lib.rs`, `rmake.rs`.

## Integration Points

The local `rmake.rs` or a Rust fixture uses this native source in the `native-link-modifier-whole-archive` scenario. It bridges Rust code to the system C/C++ toolchain, object/archive generation, or platform linker behavior.

## Risks

- Archive extraction and constructor execution depend on linker options such as whole-archive and section garbage collection.

## Test/Build Signals

- The native toolchain must compile this fixture and link it with the Rust artifacts without unresolved symbols or unexpected archive extraction.
