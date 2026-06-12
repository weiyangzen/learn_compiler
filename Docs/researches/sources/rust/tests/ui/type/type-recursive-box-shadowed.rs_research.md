# Research: sources/rust/tests/ui/type/type-recursive-box-shadowed.rs

## Purpose
This Rust UI test covers Rust type-system UI behavior. The local stress points are recursive types, diagnostic suggestions. Top-level comments frame the case as: `FIXME(compiler-errors): This fixup should suggest the full box path, not just Box`.

## Important APIs/Data Structures
- Important declarations include `struct Box` at line 3; `struct Foo` at line 7; `fn main` at line 12.

## Control Flow
The test is driven from `main`, which constructs the key expressions that force type checking, inference, or diagnostic emission. Inline diagnostic annotations mark the exact statements or items expected to fail, keeping the control-flow focus on compiler behavior rather than runtime execution.

## Dependencies
only the Rust standard/prelude surface visible in this source file.

## Integration Points
- Integrated directly into Rust compiletest as a standalone UI test file.
- Inline annotations connect source spans to expected diagnostics, so `.stderr` output and compiler wording are likely coupled to this file.

## Risks
- Expected-error annotations make this test fragile to diagnostic span, label, and suggestion changes.

## Test/Build Signals
- No explicit compiletest directives are present, so default UI-test behavior applies.
- Inline diagnostic signal: error=1.
- Representative annotations: error at line 8 (`recursive type `Foo` has infinite size`).
- The expected outcome is compile failure with diagnostics matching the annotations and generated stderr.
