# Research: sources/rust/tests/ui/type/type-alias-bounds.rs

## Purpose
This Rust UI test covers Rust type-system UI behavior. The local stress points are associated types, diagnostic suggestions, well-formedness. Top-level comments frame the case as: `Test ignored_generic_bounds lint warning about bounds in type aliases.`; `If any of the bounds above would matter, the code below would be rejected.`; `This can be seen when replacing the type aliases above by newtype structs.`.

## Important APIs/Data Structures
- Important declarations include `type SVec` at line 8; `type S2Vec` at line 10; `type VVec` at line 12; `type WVec` at line 14; `type W2Vec` at line 16; `static STATIC` at line 19; `fn foo` at line 21; `struct Sendable` at line 42; `type MySendable` at line 43; `trait Bound` at line 47; `type T1` at line 48; `type T2` at line 49; `type T4` at line 54; `type T5` at line 57; 2 additional item declarations.

## Control Flow
The test is driven from `main`, which constructs the key expressions that force type checking, inference, or diagnostic emission. Inline diagnostic annotations mark the exact statements or items expected to fail, keeping the control-flow focus on compiler behavior rather than runtime execution.

## Dependencies
imports `std::rc::Rc`; UI-test directives `@ check-pass`.

## Integration Points
- Integrated directly into Rust compiletest as a standalone UI test file.
- Compiletest directives in the source select revisions, editions, flags, pass/fail mode, or environment setup.
- Inline annotations connect source spans to expected diagnostics, so `.stderr` output and compiler wording are likely coupled to this file.

## Risks
- Lifetime wording or region-inference behavior can shift diagnostics without changing the minimal source.
- Expected-error annotations make this test fragile to diagnostic span, label, and suggestion changes.

## Test/Build Signals
- Directives: `@ check-pass`.
- Inline diagnostic signal: warn=9.
- Representative annotations: warn at line 9 (`bounds on generic parameters in type aliases are not enforced [type_alias_bounds]`); warn at line 11 (`where clauses on type aliases are not enforced [type_alias_bounds]`); warn at line 13 (`bounds on generic parameters in type aliases are not enforced [type_alias_bounds]`); warn at line 15 (`bounds on generic parameters in type aliases are not enforced [type_alias_bounds]`); warn at line 17 (`where clauses on type aliases are not enforced [type_alias_bounds]`); warn at line 48 (`are not enforced`).
- The file is expected to type-check without producing the annotated failure output.
