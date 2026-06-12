# Research: sources/rust/tests/ui/typeck/issue-80207-unsized-return.rs

## Purpose
This Rust UI test covers type checking diagnostics and recovery. The local stress points are trait objects. It is tied to regression issue(s) #80207.

## Important APIs/Data Structures
- Important declarations include `trait Foo` at line 3; `fn do_stuff` at line 4; `trait Bar` at line 7; `type Output` at line 8; `impl` at line 11; `fn do_stuff` at line 15; `fn main` at line 20.

## Control Flow
The test is driven from `main`, which constructs the key expressions that force type checking, inference, or diagnostic emission.

## Dependencies
UI-test directives `@ check-pass`.

## Integration Points
- Integrated directly into Rust compiletest as a standalone UI test file.
- Compiletest directives in the source select revisions, editions, flags, pass/fail mode, or environment setup.

## Risks
- The main risk is accidentally broadening or narrowing the type-checking scenario so it no longer exercises the intended compiler path.

## Test/Build Signals
- Directives: `@ check-pass`.
- Inline diagnostic signal: no inline `//~` diagnostics in this source file.
- The file is expected to type-check without producing the annotated failure output.
