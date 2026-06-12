# Research: sources/rust/tests/ui/debuginfo/debuginfo_with_uninhabitable_field_and_unsized.rs

## Purpose
This build-pass regression test covers debuginfo generation for a generic dynamically sized type that also contains an uninhabited field through a helper struct. It fixes coverage for issue 94149.

## Important APIs/Data Structures
`Foo<T: FooTrait + ?Sized>` contains `FooBase` and unsized `value: T`. `FooBase` contains `cls: Bar`, where `Bar` is a fieldless enum and therefore uninhabited. `FooTrait` is the unsized trait bound.

## Control Flow
`main()` instantiates `Foo::<dyn FooTrait>::new()`. The generic `new()` returns `Box<Foo<T>>` and is deliberately `todo!()`, so the build test only needs compilation.

## Dependencies
It depends on `Box`, trait-object unsizing, `todo!`, and rustc debuginfo generation with `-Cdebuginfo=2`.

## Integration Points
The test exercises layout/debuginfo interaction for DST tails and uninhabited fields in aggregate types.

## Risks
Executing the binary would panic because `new()` is `todo!()`. The directive must remain `build-pass`, not `run-pass`.

## Test/Build Signals
Expected signal is successful compilation with debuginfo enabled.
