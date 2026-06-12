# Research: sources/rustc_codegen_gcc/example/arbitrary_self_types_pointers_and_wrappers.rs

## Purpose
This run-pass example checks arbitrary self types, unsizing, and dispatch through wrapper pointer types.

## Important APIs/Data Structures
`Ptr<T>` wraps `Box<T>` and implements `Deref`, `CoerceUnsized`, and `DispatchFromDyn`. `Wrapper<T>` wraps a value and implements the same coercion traits. `Trait` defines methods with receivers `Ptr<Wrapper<Self>>`, `Wrapper<Ptr<Self>>`, and `Wrapper<Ptr<Wrapper<Self>>>`.

## Control Flow
`main` constructs concrete `i32` values through nested pointer/wrapper shapes, coerces them to corresponding `dyn Trait` receiver forms, invokes the arbitrary-self methods, and asserts returned values `5`, `6`, and `7`.

## Dependencies
It depends on unstable features `arbitrary_self_types`, `unsize`, `coerce_unsized`, `dispatch_from_dyn`, and `rustc_attrs`, plus standard `Box` and ops traits.

## Integration Points
`std_tests` compiles and runs this example as an AOT binary. It probes codegen support for receiver ABI, trait object dispatch, and pointer metadata through custom wrappers.

## Risks
The test assumes exact coercion behavior for nested wrappers and dynamic dispatch. Backend regressions may appear as incorrect vtable/metadata handling rather than compile errors.

## Test/Build Signals
Successful execution means all three assertions pass. Failures point at unsizing, dynamic receiver, or arbitrary-self dispatch codegen issues.
