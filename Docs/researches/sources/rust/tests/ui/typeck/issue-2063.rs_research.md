# Research: sources/rust/tests/ui/typeck/issue-2063.rs

## Purpose
This Rust UI test covers type checking diagnostics and recovery. It is tied to regression issue(s) #2063. Top-level comments frame the case as: `test that autoderef of a type like this does not`; `cause compiler to loop.  Note that no instances`; `of such a type could ever be constructed.`.

## Important APIs/Data Structures
- Important declarations include `struct T` at line 6; `trait ToStr2` at line 8; `fn my_to_string` at line 9; `impl ToStr2` at line 12; `fn my_to_string` at line 13; `fn new_t` at line 17; `fn main` at line 21.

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
