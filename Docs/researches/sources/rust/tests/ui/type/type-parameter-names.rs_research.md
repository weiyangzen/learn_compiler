# Research: sources/rust/tests/ui/type/type-parameter-names.rs

## Purpose
This Rust UI test covers Rust type-system UI behavior. Top-level comments frame the case as: `Test that we print out the names of type parameters correctly in`; `our error messages.`; `related issue <https://github.com/rust-lang/rust/issues/2951>`.

## Important APIs/Data Structures
- Important declarations include `fn foo` at line 7; `fn bar` at line 15; `fn main` at line 24.

## Control Flow
The test is driven from `main`, which constructs the key expressions that force type checking, inference, or diagnostic emission. Inline diagnostic annotations mark the exact statements or items expected to fail, keeping the control-flow focus on compiler behavior rather than runtime execution.

## Dependencies
UI-test directives `@ dont-require-annotations: NOTE`.

## Integration Points
- Integrated directly into Rust compiletest as a standalone UI test file.
- Compiletest directives in the source select revisions, editions, flags, pass/fail mode, or environment setup.
- Inline annotations connect source spans to expected diagnostics, so `.stderr` output and compiler wording are likely coupled to this file.

## Risks
- Expected-error annotations make this test fragile to diagnostic span, label, and suggestion changes.

## Test/Build Signals
- Directives: `@ dont-require-annotations: NOTE`.
- Inline diagnostic signal: error=2, note=6.
- Representative annotations: error at line 9 (`mismatched types`); note at line 10 (`expected type parameter `Bar`, found type parameter `Foo``); note at line 11 (`expected type parameter `Bar``); note at line 12 (`found type parameter `Foo``); error at line 18 (`mismatched types`); note at line 19 (`expected type parameter `Foo`, found type parameter `Bar``).
- The expected outcome is compile failure with diagnostics matching the annotations and generated stderr.
