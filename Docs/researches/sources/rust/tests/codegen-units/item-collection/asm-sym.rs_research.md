# Research: sources/rust/tests/codegen-units/item-collection/asm-sym.rs

## Purpose
- Codegen-unit item collection test that constrains which monomorphized items are discovered for translation.
- It marks 5 expected monomorphization/item-collection entries with `MONO_ITEM` annotations.
- It carries 5 expected diagnostic or known-failure markers.
- Source has 23 lines and lives in `sources/rust/tests/codegen-units/item-collection`.
- Detected 2 compiletest directive lines.
- Extracted 5 named declarations or implementation blocks for review.

## Important APIs/Data Structures
- `f`: unsafe function declared as `pub unsafe fn f()`.
- `fun`: function declared as `fn fun()`.
- `g`: unsafe function declared as `pub unsafe fn g()`.
- `S`: compile-time/global item declared as `static S: usize = 1;`.
- `S`: compile-time/global item declared as `static S: usize = 2;`.

## Control Flow
- The file is primarily a compile/codegen fixture; individual exported or private functions are compiled so test annotations can match their generated artifacts.
- Unsafe operations are intentionally present and make backend lowering or validity assumptions part of the test surface.

## Dependencies
- `//@ needs-asm-support`
- `//@ compile-flags: -Ccodegen-units=1 --crate-type=lib`

## Integration Points
- Compiletest consumes the leading `//@` directives for revisions, flags, target filters, auxiliary builds, and expected failure modes.
- The codegen-units item collector consumes `MONO_ITEM` annotations to compare expected and discovered mono items.
- Auxiliary crates, imports, or compile flags connect this file to the test harness without requiring broader project context.

## Risks
- Unsafe code or inline assembly can depend on target-specific validity and backend details.
- CGU item expectations are brittle against inlining, monomorphization, symbol naming, and partitioning algorithm changes.
- Macro expansion may move spans and names away from the visible source locations asserted by the test.

## Test/Build Signals
- Directives: //@ needs-asm-support; //@ compile-flags: -Ccodegen-units=1 --crate-type=lib.
- Mono-item checks: 5 annotations describe expected item collection or partitioning behavior.
- Diagnostics: 5 expected error/warning markers are embedded in comments.

## Local Notes
- Representative directives: //@ needs-asm-support; //@ compile-flags: -Ccodegen-units=1 --crate-type=lib.
- Representative mono items: //~ MONO_ITEM static f::S @@ asm_sym-cgu.0[External]; //~ MONO_ITEM fn f::fun @@ asm_sym-cgu.0[External]; //~ MONO_ITEM fn g @@ asm_sym-cgu.0[External]; //~ MONO_ITEM static g::S @@ asm_sym-cgu.0[Internal]; //~ MONO_ITEM fn g::fun @@ asm_sym-cgu.0[Internal].
