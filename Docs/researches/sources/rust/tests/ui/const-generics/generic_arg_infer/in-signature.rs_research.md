# Research: sources/rust/tests/ui/const-generics/generic_arg_infer/in-signature.rs

## Purpose
This Rust UI test exercises const generic argument inference. The file is scoped to `sources/rust/tests/ui/const-generics/generic_arg_infer` and uses the Rust test harness conventions embedded in comments and expected-diagnostic annotations.
Expected behavior signal: compile-fail UI test; inline `//~` annotations describe expected diagnostics.
No explicit `//@` harness directive appears in the source; the test is driven by the source shape and any companion UI expectation files.

## Important APIs/Data Structures
Primary declarations and items:
- `line 3: struct Foo<const N: usize>;`
- `line 4: struct Bar<T, const N: usize>(T);`
- `line 6: fn arr_fn() -> [u8; _] {`
- `line 11: fn ty_fn() -> Bar<i32, _> {`
- `line 16: fn ty_fn_mixed() -> Bar<_, _> {`
- `line 21: const ARR_CT: [u8; _] = [0; 3];`
- `line 23: static ARR_STATIC: [u8; _] = [0; 3];`
- `line 25: const TY_CT: Bar<i32, _> = Bar::<i32, 3>(0);`
- `line 27: static TY_STATIC: Bar<i32, _> = Bar::<i32, 3>(0);`
- `line 29: const TY_CT_MIXED: Bar<_, _> = Bar::<i32, 3>(0);`
- `line 31: static TY_STATIC_MIXED: Bar<_, _> = Bar::<i32, 3>(0);`
- `line 33: trait ArrAssocConst {`
- Additional declarations are present (13 more), but the key surface is summarized above.
Const-generic constructs worth tracking:
- array lengths: `[u8; _]`; `[0; 3]`
- const generic arguments: `<const N: usize>`; `<T, const N: usize>`; `<i32, _>`; `::<i32, 3>`; `<_, _>`

## Control Flow
There is no meaningful runtime control flow beyond item definition and type checking. The harness mainly exercises parsing, lowering, trait solving, const-evaluatability, and diagnostics during compilation.
Expected diagnostic flow is encoded inline with `//~` markers. Notable annotations include:
- `line 7: ^ ERROR the placeholder `_` is not allowed within types on item signatures for return types`
- `line 12: ^ ERROR the placeholder `_` is not allowed within types on item signatures for return types`
- `line 17: ^ ERROR the placeholder `_` is not allowed within types on item signatures for return types`
- `line 22: ^ ERROR the placeholder `_` is not allowed within types on item signatures for constants`
- `line 24: ^ ERROR the placeholder `_` is not allowed within types on item signatures for static variables`
- `line 26: ^ ERROR the placeholder `_` is not allowed within types on item signatures for constants`
- `line 28: ^ ERROR the placeholder `_` is not allowed within types on item signatures for static variables`
- `line 30: ^ ERROR the placeholder `_` is not allowed within types on item signatures for constants`
- Additional expected diagnostics are present (9 more).

## Dependencies
No nonlocal Rust dependencies are imported in the source. The compiler harness and standard prelude provide the surrounding environment.

## Integration Points
This report treats the file as a standalone UI test input. It integrates with rustc's UI test harness through compile directives, inline expected diagnostics, feature gates, and any auxiliary crate directives.
The tested compiler areas include const argument parsing/lowering, abstract const construction, const-evaluatability predicates, trait selection/coherence, inference, and diagnostic rendering as applicable to the declarations above.

## Risks
- diagnostic wording or span changes can invalidate stderr expectations even when semantic behavior is unchanged.

## Test/Build Signals
- Harness expectation: compile-fail UI test; inline `//~` annotations describe expected diagnostics.
- Source size: 62 lines; expected diagnostic markers: 17; explicit directives: 0.
- Any compiler change touching this area should compare the emitted stderr against the annotated diagnostics for span and wording stability.
