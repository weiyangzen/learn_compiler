# Research: sources/rust/tests/ui/typeck/issue-2063-resource.rs

## Purpose
This Rust UI test covers type checking diagnostics and recovery. It is tied to regression issue(s) #2063. Top-level comments frame the case as: `test that autoderef of a type like this does not`; `cause compiler to loop.  Note that no instances`; `of such a type could ever be constructed.`.

## Important APIs/Data Structures
- Important declarations include `struct S` at line 7; `struct X` at line 12; `fn main` at line 14.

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
