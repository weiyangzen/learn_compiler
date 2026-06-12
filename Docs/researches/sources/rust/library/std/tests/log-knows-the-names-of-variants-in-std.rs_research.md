# Research: sources/rust/library/std/tests/log-knows-the-names-of-variants-in-std.rs

## Purpose
This regression test checks that `Debug` formatting preserves enum variant names for a locally defined enum in a std test context.

## Important APIs/Data Structures
The enum `foo` has variants `bar`, `baz`, and `quux`. It derives `Clone` and `Debug`. `check_log<T: Debug>` compares an expected string to `format!("{v:?}")`.

## Control Flow
The test calls `check_log` for each enum variant, passing the expected variant name string and the value to format.

## Dependencies
The file depends on derived `Debug`, `Clone`, and `std::fmt::Debug`. It does not depend on logging infrastructure despite the historical test name.

## Integration Points
It integrates with compiler-derived `Debug` output and std formatting. The lower-case enum and variant names also exercise non-CamelCase identifiers as formatted names.

## Risks
The test would catch a regression where derived `Debug` loses or renames variants in std builds. It does not cover payload variants or custom `Debug`.

## Test/Build Signals
Success is exact string equality from `format!("{:?}")` for all three variants.
