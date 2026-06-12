# Research: sources/rustc_codegen_gcc/example/dst-field-align.rs

## Purpose
This run-pass example verifies correct alignment and addressing of dynamically sized fields, including nested DSTs and drop-flag interactions.

## Important APIs/Data Structures
`Foo<T: ?Sized>` has a sized `u16` field followed by unsized-capable `b`. `Baz<T: ?Sized>` tests zero-offset DSTs. `HasDrop<T: ?Sized>` includes a `Box` field and DST-capable data. Trait `Bar` is implemented for `usize`.

## Control Flow
`main` first checks zero-offset access through `Baz<dyn Bar>`, then compares the address of `Foo<usize>::b` before and after coercion to `Foo<dyn Bar>`. It tests nested `Foo<Foo<dyn Bar>>`, destructuring of DST references, and coercion of `HasDrop<Baz<[i32; 4]>>` to `HasDrop<Baz<[i32]>>`.

## Dependencies
It depends on standard `Box`, trait objects, DST coercions, and drop glue.

## Integration Points
`std_tests` compiles and runs it as `dst_field_align`. It targets layout and pointer metadata paths in the backend.

## Risks
Incorrect field-offset calculation for DST tails can still compile but produce wrong pointers or failed assertions. Drop flags and nested DST metadata increase layout sensitivity.

## Test/Build Signals
All assertions must pass. A failure indicates layout, unsizing, field projection, or fat-pointer codegen regression.
