# Research: sources/rust/tests/ui/debuginfo/debuginfo-type-name-layout-ice-94961-2.rs

## Purpose
This is a second issue 94961 build-fail regression, using an enum variant field instead of a tuple struct field. It checks that debuginfo type-name generation remains robust when enum layout fails.

## Important APIs/Data Structures
`Foo<T>` is a public enum with variant `Bar([T; usize::MAX])`. `foo()` calls `std::mem::size_of::<Foo<u8>>()`.

## Control Flow
Compiling the `rlib` forces layout for `Foo<u8>` and should report a type-size error. The source uses human error format because line placement can vary by target.

## Dependencies
The only runtime API referenced is `std::mem::size_of`; the important dependency is rustc's debuginfo path enabled by `-C debuginfo=2`.

## Integration Points
It integrates enum layout validation, diagnostic emission, and debuginfo type-name construction.

## Risks
Target-specific layout diagnostics may move between lines, so the test uses a flexible `RAW` expectation. Tightening spans could make it brittle.

## Test/Build Signals
Expected signal is build failure, not ICE, with a raw diagnostic that `[u8; usize::MAX]` is too large for the target architecture.
