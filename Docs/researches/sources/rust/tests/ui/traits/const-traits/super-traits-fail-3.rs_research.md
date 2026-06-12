# Research: sources/rust/tests/ui/traits/const-traits/super-traits-fail-3.rs
## Purpose
This Rust UI test exercises const trait semantics in `sources/rust/tests/ui/traits/const-traits/super-traits-fail-3.rs`. Its expected harness mode is check-pass, so the file is primarily a regression fixture for compiler behavior rather than a reusable library module. An in-file comment frames the scenario as: yyy: feature enabled, Foo is const, Bar is const

## Important APIs/Data Structures
- Line 15: `const trait`.
- Line 15: `fn a`.
- Line 16: `const trait`.
- Line 17: `trait Foo`.
- Line 17: `fn a`.
- Line 19: `const trait`.
- Line 20: `const trait`.
- Line 21: `const trait`.
- Line 27: `trait Bar`.
- Line 29: `const trait`.
- Line 34: `const fn`.
- Line 37: `const trait`.
- Line 39: `trait bound`.
- Line 40: `const method`.
- Line 41: `const method`.
- Line 44: `fn main`.
- Line 34: associated or free item `foo`.
- Line 44: associated or free item `main`.

## Control Flow
- Execution or type checking enters `main` at line 44, where the fixture instantiates the relevant obligations.
- Const-trait obligations are introduced through const impls, `~const` bounds, const contexts, or feature gates.
- Generic parameters are instantiated through impls/functions so inference and well-formedness can be observed.
- The fixture should type-check or run through the UI harness without annotated compiler diagnostics.

## Dependencies
- Revision directive `//@ revisions: yyy yyn yny ynn nyy nyn nny nnn` runs the same source under multiple configurations.

## Integration Points
- Integrated through Rust UI test harness path conventions under `tests/ui/traits`; sibling `.stderr`, `.stdout`, or revision output files provide golden output when present.
- Uses UI revisions to compare behavior across solver modes or feature configurations from the same source body.
- Exercises unstable const trait plumbing that connects parsing, feature gating, trait selection, and const-eval eligibility.

## Risks
- Diagnostic wording, span placement, and suggestion text are part of the contract for compile-fail UI tests and can break golden files even when semantics are unchanged.

## Test/Build Signals
- Harness directive: `//@ compile-flags: -Znext-solver`.
- Harness directive: `//@ revisions: yyy yyn yny ynn nyy nyn nny nnn`.
- Harness directive: `//@[yyy] check-pass`.
- Inferred test mode: `check-pass`.
- No inline `//~` diagnostics were found, so successful checking/running is the primary signal.
