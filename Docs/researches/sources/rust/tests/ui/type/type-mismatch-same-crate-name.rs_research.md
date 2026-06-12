# Research: sources/rust/tests/ui/type/type-mismatch-same-crate-name.rs

## Purpose
This Rust UI test covers Rust type-system UI behavior. The local stress points are diagnostic suggestions, type mismatch reporting. Top-level comments frame the case as: `This tests the extra note reported when a type error deals with`; `seemingly identical types.`; `The main use case of this error is when there are two crates imported`.

## Important APIs/Data Structures
- Important declarations include `fn main` at line 12.

## Control Flow
The test is driven from `main`, which constructs the key expressions that force type checking, inference, or diagnostic emission. Inline diagnostic annotations mark the exact statements or items expected to fail, keeping the control-flow focus on compiler behavior rather than runtime execution.

## Dependencies
extern crates `crate_a1 as a`; UI-test directives `@ aux-build:crate_a1.rs`, `@ aux-build:crate_a2.rs`.

## Integration Points
- Builds one or more auxiliary crates before compiling this test, so cross-crate visibility and metadata are part of the scenario.
- Compiletest directives in the source select revisions, editions, flags, pass/fail mode, or environment setup.
- Inline annotations connect source spans to expected diagnostics, so `.stderr` output and compiler wording are likely coupled to this file.

## Risks
- Expected-error annotations make this test fragile to diagnostic span, label, and suggestion changes.

## Test/Build Signals
- Directives: `@ aux-build:crate_a1.rs`; `@ aux-build:crate_a2.rs`.
- Inline diagnostic signal: error=2, help=2, note=8.
- Representative annotations: error at line 18 (`mismatched types`); note at line 19 (`expected `main::a::Foo`, found a different `main::a::Foo``); note at line 20 (`arguments to this function are incorrect`); note at line 21 (`there are multiple different versions of crate `crate_a1` in the dependency graph`); note at line 22 (`function defined here`); help at line 23 (`you can use `cargo tree` to explore your dependency tree`).
- The expected outcome is compile failure with diagnostics matching the annotations and generated stderr.
