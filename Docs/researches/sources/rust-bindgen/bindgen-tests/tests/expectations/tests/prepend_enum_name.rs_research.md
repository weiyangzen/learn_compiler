# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/prepend_enum_name.rs

## Purpose

Prepended enum constant names: alias `foo` and constants `FOO_BAR`/`FOO_BAZ` preserve C enum-style names as Rust constants. This report treats the checked-in Rust as the authoritative artifact for this work item.

## Important APIs/Data Structures

The public surface includes type aliases: `foo`; constants: `FOO_BAR`, `FOO_BAZ`.

## Control Flow

There is little runtime algorithmic flow: the file is primarily a generated ABI snapshot whose behavior is enforced by type definitions, constants, and compile-time layout checks.

## Dependencies

`std::os::raw` C integer and character aliases.

## Integration Points

Integrates with the bindgen expectation suite as the canonical Rust output for this header scenario.

## Risks

Enum representation and discriminant choices must remain stable across compiler targets and source-header changes.

## Test/Build Signals

Top-level `allow` attributes suppress naming/dead-code warnings expected from generated FFI bindings.
