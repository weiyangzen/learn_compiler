# Research: sources/rust/tests/ui/type/mutually-recursive-types.rs

## Purpose
This Rust UI test covers Rust type-system UI behavior. The local stress points are recursive types. Top-level comments frame the case as: `! Test that mutually recursive type definitions are properly handled by the compiler.`; `! This checks that types can reference each other in their definitions through`; `! Box indirection, creating cycles in the type dependency graph.`.

## Important APIs/Data Structures
- Important declarations include `enum Colour` at line 8; `enum Tree` at line 15; `enum List` at line 21; `enum SmallList` at line 27; `fn main` at line 32.

## Control Flow
The test is driven from `main`, which constructs the key expressions that force type checking, inference, or diagnostic emission.

## Dependencies
UI-test directives `@ run-pass`.

## Integration Points
- Integrated directly into Rust compiletest as a standalone UI test file.
- Compiletest directives in the source select revisions, editions, flags, pass/fail mode, or environment setup.

## Risks
- The main risk is accidentally broadening or narrowing the type-checking scenario so it no longer exercises the intended compiler path.

## Test/Build Signals
- Directives: `@ run-pass`.
- Inline diagnostic signal: no inline `//~` diagnostics in this source file.
- The file is expected to compile and run successfully under compiletest.
