# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/issue-639-typedef-anon-field.rs

## Purpose
validates generated names for typedefs of anonymous fields.

## Important APIs/Data Structures
structs `Foo`, `Foo_Bar`, `Baz`, and `Baz_Bar`.

## Control Flow
declaration-only snapshot.

## Dependencies
standalone `repr(C)` structs and primitive fields.

## Integration Points
integrates anonymous field typedef naming with Rust item naming.

## Risks
risk is duplicate names, missing anonymous field structs, or incorrect field nesting.

## Test/Build Signals
layout assertions for the parent and anonymous-field structs are the build signal.
