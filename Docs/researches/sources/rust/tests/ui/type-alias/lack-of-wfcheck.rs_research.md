# Research: sources/rust/tests/ui/type-alias/lack-of-wfcheck.rs

## Purpose
This Rust UI test covers type alias checking and diagnostics. The local stress points are trait objects, associated types, const generics or const contexts, well-formedness. Top-level comments frame the case as: `Demonstrate that we don't check the definition site of (eager) type aliases for well-formedness.`; `Listed below are ill-formed type system entities which we don't reject since they appear inside`; `the definition of (eager) type aliases. These type aliases are intentionally not referenced from`.

## Important APIs/Data Structures
- Important declarations include `type UnsatTraitBound0` at line 10; `type UnsatTraitBound1` at line 11; `type UnsatOutlivesBound` at line 12; `type Diverging` at line 14; `type DynIncompat0` at line 16; `type DynIncompat1` at line 18; `type Several` at line 22; `trait HasAssocConst` at line 24; `trait HasGenericAssocType` at line 25; `fn main` at line 27.

## Control Flow
The test is driven from `main`, which constructs the key expressions that force type checking, inference, or diagnostic emission. Looping constructs are present and may affect break-value typing, iterator lookup, or divergence handling.

## Dependencies
UI-test directives `@ check-pass`.

## Integration Points
- Integrated directly into Rust compiletest as a standalone UI test file.
- Compiletest directives in the source select revisions, editions, flags, pass/fail mode, or environment setup.

## Risks
- Lifetime wording or region-inference behavior can shift diagnostics without changing the minimal source.

## Test/Build Signals
- Directives: `@ check-pass`.
- Inline diagnostic signal: no inline `//~` diagnostics in this source file.
- The file is expected to type-check without producing the annotated failure output.
