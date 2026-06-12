# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/prepend-enum-constified-variant.rs

## Purpose

Constified enum variant naming: enum `AVCodecID` and constant `AV_CODEC_ID_TTF` show prepend behavior for constified variants. This report treats the checked-in Rust as the authoritative artifact for this work item.

## Important APIs/Data Structures

The public surface includes enums: `AVCodecID`; constants: `AV_CODEC_ID_TTF`.

## Control Flow

There is little runtime algorithmic flow: the file is primarily a generated ABI snapshot whose behavior is enforced by type definitions, constants, and compile-time layout checks.

## Dependencies

only Rust core/std language items required by the generated binding snapshot.

## Integration Points

Integrates with the bindgen expectation suite as the canonical Rust output for this header scenario.

## Risks

Enum representation and discriminant choices must remain stable across compiler targets and source-header changes.

## Test/Build Signals

Top-level `allow` attributes suppress naming/dead-code warnings expected from generated FFI bindings.
