# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/opaque_typedef.rs

## Purpose

Opaque typedef replacement: aliases distinguish `ShouldBeOpaque` from `ShouldNotBeOpaque` around a `RandomTemplate` specialization. This report treats the checked-in Rust as the authoritative artifact for this work item.

## Important APIs/Data Structures

The public surface includes structs: `RandomTemplate`; type aliases: `ShouldBeOpaque`, `ShouldNotBeOpaque`; representation attributes: `repr(C)`.

## Control Flow

There is little runtime algorithmic flow: the file is primarily a generated ABI snapshot whose behavior is enforced by type definitions, constants, and compile-time layout checks.

## Dependencies

only Rust core/std language items required by the generated binding snapshot.

## Integration Points

Integrates with the bindgen expectation suite as the canonical Rust output for this header scenario.

## Risks

Opaque storage preserves size but hides invariants; constructing or copying values blindly may violate the original C++ type semantics.

## Test/Build Signals

Top-level `allow` attributes suppress naming/dead-code warnings expected from generated FFI bindings.
