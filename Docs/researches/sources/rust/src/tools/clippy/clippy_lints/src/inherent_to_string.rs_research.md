# Research: sources/rust/src/tools/clippy/clippy_lints/src/inherent_to_string.rs

## Purpose
This file implements `INHERENT_TO_STRING` and `INHERENT_TO_STRING_SHADOW_DISPLAY`, warning on inherent `to_string(&self) -> String` methods and elevating severity when the type also implements `Display`.

## Important APIs/Data Structures
`InherentToString` is a `LateLintPass`. `check_impl_item` identifies safe Rust ABI inherent methods named `to_string` with only an implicit self parameter, only lifetime generics, and `String` return type. `show_lint` determines whether the receiver type implements `Display`.

## Control Flow
The checker filters out expanded code, trait-required methods, unsafe/non-Rust ABI methods, methods with extra parameters, and methods with type/const generics. Matching methods call `show_lint`, which peels the self receiver type, checks `Display` implementation, and emits either a style help to implement `Display` or a correctness help to remove the shadowing inherent method.

## Dependencies
The implementation depends on rustc HIR impl items, ABI/safety information, `return_ty`, lang item lookup for `String`, diagnostic item lookup for `Display`, trait implementation probing, and trait-ref detection for methods.

## Integration Points
This standalone pass complements Rust's blanket `ToString` implementation for `Display` types by encouraging the trait-based API.

## Risks
The lint is signature-specific and skips methods with extra generics or altered ABI. It assumes an inherent `to_string` is less desirable than `Display`, which may conflict with intentional API designs.

## Test/Build Signals
Tests should cover inherent methods with and without `Display`, trait impl methods, unsafe methods, extern ABI methods, extra arguments, generic parameters, lifetime-only parameters, macro expansions, and non-`String` return types.
