# Research: sources/rust/src/tools/clippy/clippy_lints/src/matches/match_as_ref.rs

## Purpose
Detects manual `Option::as_ref` or `Option::as_mut` implementations written as matches returning `Some(ref_binding)` or `None`.

## Important APIs/Data Structures
Exports `check(cx, ex, arms, expr)`. The key helper is `as_ref_some_arm`, which detects `Some(ref v) => Some(v)` and returns the binding mutability.

## Control Flow
The checker requires exactly two unguarded arms, one `None` arm and one Some arm with an explicit `ref` or `ref mut` binding returned inside `Some`. It verifies the input and output are Options and the output inner type is a reference. It chooses `.as_ref()` or `.as_mut()`, adds an optional `.map(|x| x as _)` when the inner types differ, and handles `ref mut` downcast to shared reference with a note.

## Dependencies
Uses Option type argument extraction, Some/None helpers, HIR pattern matching, type mutability checks, `Sugg`, and Clippy diagnostics.

## Integration Points
Part of the parent `matches` lint module under `MATCH_AS_REF`. `manual_utils` checks this lint's allowance to avoid suggesting `map` for cases better represented as `as_ref`.

## Risks
The lint only catches explicit reference bindings. Type casts through `.map(|x| x as _)` are conservative but may need user review when coercions are subtle.

## Test/Build Signals
Tests should include `ref` and `ref mut`, output `Option<&T>` and `Option<&mut T>`, mutable-to-shared downcast, cast-needed cases, guarded arms, non-Option matches, and body expressions not returning the binding.
