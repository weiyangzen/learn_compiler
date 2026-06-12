# Research: sources/rust/tests/ui/typeck/auxiliary/public-dep.rs

## Purpose
This Rust UI test covers type checking diagnostics and recovery.

## Important APIs/Data Structures
- Important declarations include `struct B` at line 7; `impl A` at line 9; `fn foo` at line 10.
- Because this is an auxiliary crate, its exported items are intended to be consumed by a paired UI test rather than to emit diagnostics on their own.

## Control Flow
The file is organized around helper functions whose signatures or bodies instantiate the type-system case under test.

## Dependencies
imports `private_dep::A`; extern crates `private_dep`; UI-test directives `@ aux-crate:priv:private_dep=private-dep.rs`, `@ compile-flags: -Zunstable-options`.

## Integration Points
- Integrated as a support crate through `aux-build` or cross-crate test directives from neighboring UI tests.
- Compiletest directives in the source select revisions, editions, flags, pass/fail mode, or environment setup.

## Risks
- Changing exported item names or visibility can break dependent tests even if this file still compiles alone.

## Test/Build Signals
- Directives: `@ aux-crate:priv:private_dep=private-dep.rs`; `@ compile-flags: -Zunstable-options`.
- Inline diagnostic signal: no inline `//~` diagnostics in this source file.
- The expected outcome is inferred from compiletest defaults or from a companion test that depends on this auxiliary file.
