# Research: sources/rust/tests/ui/type-alias/unresolved-assoc-ty-suggest-trait.rs

## Purpose
This Rust UI test covers type alias checking and diagnostics. The local stress points are associated types, const generics or const contexts, diagnostic suggestions. It is tied to regression issue(s) #125789. Top-level comments frame the case as: `Ensure that we don't suggest *type alias bounds* for **eager** type aliases.`; `issue: rust-lang/rust#125789`.

## Important APIs/Data Structures
- Important declarations include `trait Trait` at line 7; `type AssocOf` at line 9; `type AssokOf` at line 13; `trait Parametrized` at line 18; `type Proj` at line 19; `type ProjOf` at line 22; `fn main` at line 26.

## Control Flow
The test is driven from `main`, which constructs the key expressions that force type checking, inference, or diagnostic emission. Inline diagnostic annotations mark the exact statements or items expected to fail, keeping the control-flow focus on compiler behavior rather than runtime execution.

## Dependencies
UI-test directives `@ revisions: eager lazy`.

## Integration Points
- Integrated directly into Rust compiletest as a standalone UI test file.
- Compiletest directives in the source select revisions, editions, flags, pass/fail mode, or environment setup.
- Inline annotations connect source spans to expected diagnostics, so `.stderr` output and compiler wording are likely coupled to this file.

## Risks
- Lifetime wording or region-inference behavior can shift diagnostics without changing the minimal source.
- Expected-error annotations make this test fragile to diagnostic span, label, and suggestion changes.

## Test/Build Signals
- Directives: `@ revisions: eager lazy`.
- Inline diagnostic signal: error=3, help=7.
- Representative annotations: error at line 9 (`associated type `Assoc` not found for `T``); help at line 10 (`consider fully qualifying the associated type`); help at line 11 (`consider restricting type parameter `T``); error at line 13 (`associated type `Assok` not found for `T``); help at line 14 (`consider fully qualifying and renaming the associated type`); help at line 15 (`consider restricting type parameter `T``).
- The expected outcome is compile failure with diagnostics matching the annotations and generated stderr.
