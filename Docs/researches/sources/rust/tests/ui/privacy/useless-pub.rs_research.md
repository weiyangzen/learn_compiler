# Research: sources/rust/tests/ui/privacy/useless-pub.rs

## Purpose
Rust UI test for privacy checking, visibility reachability, or private-in-public diagnostics; expected diagnostics exercise `pub fn foo(&self) {} //ERROR: visibility qualifiers...`, `V1 { pub f: i32 }, //ERROR visibility qualifiers are...`, `V2(pub i32), //ERROR visibility qualifiers are not...`. The file has 16 line(s) and 339 byte(s), so it is a focused regression fixture rather than a reusable library module.

## Important APIs/Data Structures
- functions: `foo`, `main`
- structs: `A`
- enums: `Foo`
- traits: `E`

## Control Flow
- Compiletest expects the annotated diagnostics; control flow reaches privacy, resolve, macro expansion, or type-checking enough to emit those errors/warnings.
- `main` is the terminal entry point and usually instantiates or calls the tested items so access checks occur outside their defining scope.

## Dependencies
- No explicit `extern crate`, `use`, `aux-build`, or compile flag dependencies were detected inside this listed file.

## Integration Points
- Integrates with rustc UI privacy tests and expected stderr annotations for visibility, reachability, private fields, private methods, or dependency privacy.

## Risks
- Diagnostic wording, primary span placement, or privacy/reachability rules can drift and require expected-output updates.

## Test/Build Signals
- No explicit compiletest directive was found; behavior is inferred from UI annotations and default compile-fail/check behavior.
- Expected diagnostics include: `pub fn foo(&self) {} //ERROR: visibility qualifiers are not permitted here`; `V1 { pub f: i32 }, //ERROR visibility qualifiers are not permitted here`; `V2(pub i32), //ERROR visibility qualifiers are not permitted here`.
