# Research: sources/rust/tests/ui/lint/clashing-extern-fn-wasm.rs

## Purpose
Exercises rustc lint behavior for `clashing_extern_fn_wasm` using a compact UI-test crate with expected warnings or errors embedded in comments. This source is a rustc lint UI test and should be read as part of the Rust UI test suite rather than as reusable library code.

## Important APIs/Data Structures
- Crate-level attributes: #![crate_type = "lib"]
- Linkage/FFI attributes and extern surfaces: extern ABI C, extern ABI C, link(wasm_import_module = "a"), link(wasm_import_module = "b")
- Declared Rust items include fn foo, fn foo, fn names, mod wasm_non_clash, mod a, mod b.

## Control Flow
- Compiletest first applies directives such as check-pass.
- The test primarily validates successful compilation without relying on runtime behavior.
- The crate is library-like or auxiliary; compiletest consumes its declarations from another test or checks diagnostics during compilation.

## Dependencies
- Depends on rustc lint passes and compiletest expected-output comparison.

## Integration Points
- Integrates with rustc lint registration, lint-level resolution, macro expansion spans, HIR/type checking, and compiletest stderr normalization.
- The test is sensitive to how rustc translates attributes or `-C` options into native linker arguments.

## Risks
- Lint tests are sensitive to lint level precedence, macro hygiene, type-inference timing, and future changes in default lint groups.
- Unsafe/FFI constructs are present only to exercise compiler validation and should not be treated as production-safe examples.

## Test/Build Signals
- Compiletest directives: check-pass.
- Passing signal is successful compiletest execution under the selected mode and target filters.
