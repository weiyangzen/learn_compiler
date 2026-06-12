# Research: sources/rust/library/stdarch/crates/intrinsic-test/src/arm/argument.rs

## Purpose

`arm/argument.rs` provides ARM-specific parsing helpers for intrinsic argument declarations.

## Important APIs/Data Structures

The important API is `Argument<ArmIntrinsicType>::type_and_name_from_c`, which splits a C-style argument string into a type portion and an argument name.

## Control Flow

The helper trims the declaration, finds the final space, and returns the type substring before it and the name substring after it. It assumes ARM JSON argument strings follow a simple `type name` pattern.

## Dependencies

Dependencies are `ArmIntrinsicType` and the generic `common::argument::Argument` type.

## Integration Points

It is used by `arm/json_parser.rs` while converting JSON argument declarations into typed `Argument<ArmIntrinsicType>` values.

## Risks

Risks are ad hoc parsing of C declarations, especially pointers, qualifiers, or unusual spacing that do not fit the final-space split model.

## Test/Build Signals

Build/test signals are successful ARM JSON parsing and generated tests for arguments with const qualifiers, pointer suffixes, and normal vector scalar names.
