# Research: sources/rust/tests/ui/type/issue-94187-verbose-type-name.rs

## Purpose
This Rust UI test covers Rust type-system UI behavior. The local stress points are trait objects, const generics or const contexts. It is tied to regression issue(s) #94187. Top-level comments frame the case as: `Ensure the output of std::any::type_name does not change based on -Zverbose-internals`.

## Important APIs/Data Structures
- Important declarations include `fn main` at line 9; `struct Wrapper` at line 12.

## Control Flow
The test is driven from `main`, which constructs the key expressions that force type checking, inference, or diagnostic emission.

## Dependencies
imports `std::any::type_name`; UI-test directives `@ run-pass`, `@ edition: 2018`, `@ revisions: normal verbose`, `@ [verbose]compile-flags:-Zverbose-internals --verbose`.

## Integration Points
- Integrated directly into Rust compiletest as a standalone UI test file.
- Compiletest directives in the source select revisions, editions, flags, pass/fail mode, or environment setup.

## Risks
- The main risk is accidentally broadening or narrowing the type-checking scenario so it no longer exercises the intended compiler path.

## Test/Build Signals
- Directives: `@ run-pass`; `@ edition: 2018`; `@ revisions: normal verbose`; `@ [verbose]compile-flags:-Zverbose-internals --verbose`.
- Inline diagnostic signal: no inline `//~` diagnostics in this source file.
- The file is expected to compile and run successfully under compiletest.
