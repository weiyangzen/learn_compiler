# Research: sources/rust/src/tools/clippy/tests/ui/if_then_some_else_none.rs

## Purpose
This Clippy UI test fixture exercises Option-producing if expressions equivalent to bool::then. It is intentionally small and diagnostic-oriented: the file sets lint levels, constructs representative Rust code, and relies on compiletest annotations or stderr baselines to verify Clippy behavior. Source comments/directives highlight cases such as: Should issue an error.; Should issue an error when macros are used.; Should issue an error. Binary expression `o < 32` should be parenthesized..

## Important APIs/Data Structures
- Clippy lint gates: `clippy::if_then_some_else_none`, `clippy::redundant_pattern_matching`, `clippy::unnecessary_lazy_evaluations`, `clippy::manual_filter`, `clippy::let_unit_value`.
- Imports/modules used by the fixture: `mod issue15257 { struct Range { start: u8, end: u8, } fn can_be_safely_rewrite(rs: &[&Range]) -> Option<Vec<u8>> { if rs.len() == 1 && rs[0].start == rs[0].end { //~^ if_then_some_else_none Some(vec![rs[0].start]) } else { None } } fn reborrow_as_ptr(i: *mut i32) -> Option<*const i32> { let modulo = unsafe { *i % 2 };`, `mod issue15770 { fn maybe_error() -> Result<u32, &'static str> { Err("error!") } pub fn trying(b: bool) -> Result<(), &'static str> { let _x: Option<u32> = if b { Some(maybe_error()?) } else { None };`, `mod issue16176 { pub async fn foo() -> u32 { todo!() } pub async fn bar(cond: bool) -> Option<u32> { if cond { Some(foo().await) } else { None } // OK } } fn issue16269() -> Option<i32> { use std::cell::UnsafeCell;`.
- Local data types include `Range`, `Counter`.
- Implementation blocks cover `Counter`, `Iterator for Counter`.
- Callable entry points and helpers include `main`, `_msrv_1_49`, `_msrv_1_50`, `foo`, `bar`, `into_some`, `into_none`, `f`, `issue11394`, `issue13407`.
- Notable macro calls include `println`, `true`, `todo`, `matches`, `unimplemented`, `macro_rules`, `mac`, `eprintln`, which are part of the syntactic surface the UI test feeds to Clippy.

## Control Flow
- `main` is the primary driver and sequences the lint-triggering expressions so compiletest can compare diagnostics at stable spans.
- Async blocks/functions are compiled to expose future-capture behavior to the lint.
- Macro definitions or macro calls are part of the flow, so span provenance and expansion hygiene matter.
- Loop bodies provide repeated access patterns that distinguish acceptable iteration from linted forms.
- Conditional branches are used to compare linted and non-linted control-flow shapes.
- Unsafe blocks or pointer operations are present, so the fixture also checks that diagnostics do not erase required unsafety context.

## Dependencies
- The fixture mostly depends on the Rust standard library plus the Clippy lint driver used by UI tests.
- Direct dependency surface from imports/modules: `mod issue15257 { struct Range { start: u8, end: u8, } fn can_be_safely_rewrite(rs: &[&Range]) -> Option<Vec<u8>> { if rs.len() == 1 && rs[0].start == rs[0].end { //~^ if_then_some_else_none Some(vec![rs[0].start]) } else { None } } fn reborrow_as_ptr(i: *mut i32) -> Option<*const i32> { let modulo = unsafe { *i % 2 }`, `mod issue15770 { fn maybe_error() -> Result<u32, &'static str> { Err("error!") } pub fn trying(b: bool) -> Result<(), &'static str> { let _x: Option<u32> = if b { Some(maybe_error()?) } else { None }`, `mod issue16176 { pub async fn foo() -> u32 { todo!() } pub async fn bar(cond: bool) -> Option<u32> { if cond { Some(foo().await) } else { None } // OK } } fn issue16269() -> Option<i32> { std::cell::UnsafeCell`.

## Integration Points
- Integrated through Clippy compiletest UI infrastructure: the source file is compiled with the declared lint configuration and diagnostics are matched against expected output.
- Inline diagnostic markers are present (14 marker-bearing lines), making span stability part of the contract.
- Auxiliary crates or modules connect this file to sibling test inputs.

## Risks
- Small syntax changes can move spans and invalidate UI stderr expectations even when the lint logic is unchanged.
- Macro expansion and hygiene can hide the original span, so diagnostics must avoid suggesting edits in generated or ambiguous code.
- Pointer or unsafe-code examples must preserve ownership and type-safety context while still triggering the intended lint.
- Future-size or Send diagnostics can depend on capture layout and compiler lowering details.

## Test/Build Signals
- Source size: 303 lines, 256 nonblank lines. This report was derived from the listed source file only.
- Primary build signal is whether the listed Clippy lint diagnostics are emitted, suppressed, or fixed exactly as expected: `clippy::if_then_some_else_none`, `clippy::redundant_pattern_matching`, `clippy::unnecessary_lazy_evaluations`, `clippy::manual_filter`, `clippy::let_unit_value`.
- Inline annotations provide 14 local diagnostic expectations for stderr comparison.
