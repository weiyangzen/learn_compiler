# Research: sources/rust/tests/ui/privacy/sysroot-private.rs

## Purpose
Rust UI test for privacy checking, visibility reachability, or private-in-public diagnostics; expected diagnostics exercise `ERROR associated type `ExpressionStack` not found`, `[rustc_private_enabled]NOTE there is an associated...`, `ERROR cannot find trait`. The file has 43 line(s) and 1859 byte(s), so it is a focused regression fixture rather than a reusable library module.

## Important APIs/Data Structures
- functions: `trait_member`, `free_function`
- traits: `Trait`, `Trait2`
- crate attributes: `cfg_attr(rustc_private_enabled, feature(rustc_private))`, `crate_type = "lib"`

## Control Flow
- Compiletest expects the annotated diagnostics; control flow reaches privacy, resolve, macro expansion, or type-checking enough to emit those errors/warnings.

## Dependencies
- No explicit `extern crate`, `use`, `aux-build`, or compile flag dependencies were detected inside this listed file.

## Integration Points
- Integrates with rustc UI privacy tests and expected stderr annotations for visibility, reachability, private fields, private methods, or dependency privacy.

## Risks
- Diagnostic wording, primary span placement, or privacy/reachability rules can drift and require expected-output updates.

## Test/Build Signals
- No explicit compiletest directive was found; behavior is inferred from UI annotations and default compile-fail/check behavior.
- Expected diagnostics include: `ERROR associated type `ExpressionStack` not found`; `[rustc_private_enabled]NOTE there is an associated type `ExpressionStack` in the trait...`; `ERROR cannot find trait`; `NOTE not found`; `ERROR cannot find type `K``; `NOTE similarly named`; ... .
