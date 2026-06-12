# Research: sources/rust/src/tools/clippy/clippy_lints/src/from_raw_with_void_ptr.rs

## Purpose
Defines `FROM_RAW_WITH_VOID_PTR`, warning when `Box`, `Rc`, `Arc`, or `Weak` `from_raw` is called with a raw pointer to `c_void`.

## Important APIs/Data Structures
`FromRawWithVoidPtr` is a `LateLintPass`. `def_id_matches_type` maps type `DefId`s to supported owner type names.

## Control Flow
`check_expr` matches associated function calls of the form `Type::from_raw(arg)`, verifies `Type` is one of the supported pointer owners, checks that `arg` has raw pointer type, and uses `is_c_void` on the pointee. It then lints with help to cast to the appropriate concrete pointer type.

## Dependencies
Uses `MaybeResPath`, diagnostic symbols for `Arc`/`Rc`/weak types, `owned_box` lang item, HIR call paths, rustc type kinds, and Clippy type utilities.

## Integration Points
Runs on late expression traversal and targets unsafe FFI ownership reconstruction patterns.

## Risks
Only direct `Type::from_raw` syntax is handled. The lint cannot know the original allocation type, so it provides help rather than a concrete fix.

## Test/Build Signals
Tests should include `Box`, `Rc`, `Arc`, `Rc::Weak`, `Arc::Weak`, `*mut c_void`, `*const c_void`, properly cast pointers, unrelated `from_raw` methods, and type aliases/imported paths.
