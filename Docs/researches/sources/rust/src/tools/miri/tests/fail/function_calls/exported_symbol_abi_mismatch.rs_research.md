# Research: sources/rust/src/tools/miri/tests/fail/function_calls/exported_symbol_abi_mismatch.rs

## Purpose
This failing test exercises Miri validation around direct calls, extern calls, ABI compatibility, exported symbols, return-place aliasing, unwinding, and target-feature gates. Source comments describe: `Instance` caching should not suppress ABI check.. The expected diagnostic centers on [fn_ptr]^  calling a function with calling convention "Rust" using calling convention "C", [no_cache]^  calling a function with calling convention "Rust" using calling convention "C", and [cache]|  calling a function with calling convention "Rust" using calling convention "C". Key exercised mechanisms include unsafe, extern, no_mangle, transmute, and ptr.

## Important APIs/data structures
Declared items: `fn foo()`, `fn main()`, and `extern fn foo()`. Important exercised APIs/constructs: `unsafe`, `extern`, `no_mangle`, `transmute`, and `ptr`.

## Control flow
Execution enters `main` and drives the smallest sequence needed to reach the annotated behavior. Notable calls/macros in that path include `foo`, `any`, and `cfg_attr`. Unsafe blocks or declarations are part of the control path, which is expected for a Miri UB/regression fixture. The `//~ ERROR` annotation marks the operation where the harness expects interpretation to stop.

## Dependencies
Imports/modules: none beyond the Rust prelude and items declared in the file. Crate/item attributes include `no_mangle`, `cfg(any(cache, fn_ptr))`, `cfg(fn_ptr)`, `cfg(cache)`, and `cfg_attr(any(cache, fn_ptr), allow(clashing_extern_declarations))`. Semantic dependencies include `unsafe`, `extern`, `no_mangle`, `transmute`, and `ptr`.

## Integration points
Miri compiletest fail harness and stderr pattern matching, inline `//~ ERROR` annotations that bind source locations to diagnostics, and rustc/Miri ABI and foreign-item resolution.

## Risks
Call ABI and exported-symbol behavior is platform-sensitive; expected diagnostics can shift when rustc changes call ABI descriptions, symbol lookup, or unwinding enforcement. The reportable failure is tied to the annotated diagnostic text; wording churn can require blessed-output updates even when behavior remains correct. Because the test intentionally uses low-level operations, simplification by the compiler or library changes can hide the intended invalid access.

## Test/build signals
Expected signal: Miri should reject this test and match the inline diagnostic annotations. Annotated failures include `[fn_ptr]^ ERROR: calling a function with calling convention "Rust" using calling convention "C"`, `[no_cache]^ ERROR: calling a function with calling convention "Rust" using calling convention "C"`, and `[cache]| ERROR: calling a function with calling convention "Rust" using calling convention "C"`. No extra compiletest directives are present, so default Miri test configuration is the main build signal.
