# Research: sources/rust/tests/ui/typeck/issue-86721-return-expr-ice.rs

## Purpose
This Rust UI test covers type checking diagnostics and recovery. The local stress points are const generics or const contexts. It is tied to regression issue(s) #86721. Top-level comments frame the case as: `Regression test for the ICE described in #86721.`.

## Important APIs/Data Structures
- Important declarations include `trait T` at line 8; `const U` at line 9; `trait T2` at line 14; `fn foo` at line 15.

## Control Flow
The file is organized around helper functions whose signatures or bodies instantiate the type-system case under test. Inline diagnostic annotations mark the exact statements or items expected to fail, keeping the control-flow focus on compiler behavior rather than runtime execution.

## Dependencies
UI-test directives `@ revisions: rev1 rev2`.

## Integration Points
- Integrated directly into Rust compiletest as a standalone UI test file.
- Compiletest directives in the source select revisions, editions, flags, pass/fail mode, or environment setup.
- Inline annotations connect source spans to expected diagnostics, so `.stderr` output and compiler wording are likely coupled to this file.

## Risks
- Expected-error annotations make this test fragile to diagnostic span, label, and suggestion changes.

## Test/Build Signals
- Directives: `@ revisions: rev1 rev2`.
- Inline diagnostic signal: error=2.
- Representative annotations: error at line 10 (` return statement outside of function body [E0572]`); error at line 16 (` return statement outside of function body [E0572]`).
- The expected outcome is compile failure with diagnostics matching the annotations and generated stderr.
