# Research: sources/rust/tests/ui/type/type-params-in-different-spaces-1.rs

## Purpose
This Rust UI test covers Rust type-system UI behavior.

## Important APIs/Data Structures
- Important declarations include `trait BrokenAdd` at line 5; `fn broken_add` at line 6; `impl` at line 14; `fn main` at line 16.

## Control Flow
The test is driven from `main`, which constructs the key expressions that force type checking, inference, or diagnostic emission. Inline diagnostic annotations mark the exact statements or items expected to fail, keeping the control-flow focus on compiler behavior rather than runtime execution.

## Dependencies
imports `std::ops::Add`; UI-test directives `@ dont-require-annotations: NOTE`.

## Integration Points
- Integrated directly into Rust compiletest as a standalone UI test file.
- Compiletest directives in the source select revisions, editions, flags, pass/fail mode, or environment setup.
- Inline annotations connect source spans to expected diagnostics, so `.stderr` output and compiler wording are likely coupled to this file.

## Risks
- Expected-error annotations make this test fragile to diagnostic span, label, and suggestion changes.

## Test/Build Signals
- Directives: `@ dont-require-annotations: NOTE`.
- Inline diagnostic signal: error=1, note=3.
- Representative annotations: error at line 7 (`mismatched types`); note at line 8 (`expected type parameter `Self`, found type parameter `T``); note at line 9 (`expected type parameter `Self``); note at line 10 (`found type parameter `T``).
- The expected outcome is compile failure with diagnostics matching the annotations and generated stderr.
