# Research: sources/rust/tests/ui/proc-macro/attributes-on-modules-fail.rs

## Purpose
Rust UI test for procedural macro expansion, token/span handling, attributes, derives, or proc_macro API behavior; expected diagnostics exercise `type A = Y; //ERROR cannot find type `Y` in this scope`, `type A = X; //ERROR cannot find type `X` in this scope`, `#[derive(Copy)] //ERROR `derive` may only be applied...`. The file has 47 line(s) and 964 byte(s), so it is a focused regression fixture rather than a reusable library module.

## Important APIs/Data Structures
- functions: `f`, `main`
- structs: `X`, `Y`, `S`
- modules: `m`, `n`, `module`, `outer`, `inner`, `inner_inline`
- item attributes: `macro_use`, `identity_attr`, `derive(Copy)`, `empty_attr`, `derive(Empty)`, `path = "outer/inner.rs"`

## Control Flow
- Compiletest expects the annotated diagnostics; control flow reaches privacy, resolve, macro expansion, or type-checking enough to emit those errors/warnings.
- `main` is the terminal entry point and usually instantiates or calls the tested items so access checks occur outside their defining scope.

## Dependencies
- Uses `test_macros`.

## Integration Points
- Integrates with compiletest proc-macro support, where auxiliary crates are built before the test crate and macro output is checked through expansion/type checking diagnostics.

## Risks
- Diagnostic wording, primary span placement, or privacy/reachability rules can drift and require expected-output updates.
- Cross-crate ordering and crate-name assumptions are fragile if auxiliary file names, crate types, or dependency visibility change.
- Proc-macro tests are sensitive to token spacing, span hygiene, delimiter preservation, and panic formatting.
- Edition-gated syntax or resolver behavior may change the expected parse/resolve result.

## Test/Build Signals
- No explicit compiletest directive was found; behavior is inferred from UI annotations and default compile-fail/check behavior.
- Expected diagnostics include: `type A = Y; //ERROR cannot find type `Y` in this scope`; `type A = X; //ERROR cannot find type `X` in this scope`; `#[derive(Copy)] //ERROR `derive` may only be applied to `struct`s, `enum`s and `union`s`; `mod module; //ERROR file modules in proc macro input are unstable`; `mod inner; //ERROR file modules in proc macro input are unstable`.
