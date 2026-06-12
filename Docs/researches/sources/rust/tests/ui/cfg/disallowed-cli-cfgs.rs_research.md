# Research: sources/rust/tests/ui/cfg/disallowed-cli-cfgs.rs

## Purpose
Exercises conditional compilation handling through cfg attributes, cfg_attr, command-line cfg predicates, target cfgs, and recovery diagnostics. It is primarily a diagnostic/negative regression test. The file uses compiletest revisions to compare multiple configurations. The concrete case is `disallowed-cli-cfgs.rs`, so the report should be read as coverage for that named regression or language corner case.
The source has 49 lines and is classified as `cfg` based on its listed path.

## Important APIs/data structures
- Declared items include function `main`.
- Language surfaces exercised: `as` casts, lifetimes/regions, target cfgs.

## Control flow
- `main` is the compiletest entry point and drives the relevant expressions, casts, cfg-gated items, or closure calls directly.
- Cast expressions force rustc to validate source and target types, including primitive categories, pointer width, metadata, and region constraints.

## Dependencies
- Detected dependency/configuration hooks: `@ revisions: overflow_checks_ debug_assertions_ ub_checks_ sanitize_`; `@ revisions: sanitizer_cfi_generalize_pointers_ sanitizer_cfi_normalize_integers_`; `@ revisions: proc_macro_ panic_ target_feature_ unix_ windows_ target_abi_`; `@ revisions: target_arch_ target_endian_ target_env_ target_family_ target_os_`; `@ revisions: target_object_format_ target_pointer_width_ target_vendor_`; `@ revisions: target_has_atomic_ target_has_atomic_primitive_alignment_`; `@ revisions: target_has_atomic_load_store_ target_thread_local_ relocation_model_`; `@ revisions: fmt_debug_`; `@ revisions: emscripten_wasm_eh_`; `@ revisions: reliable_f16_ reliable_f16_math_ reliable_f128_ reliable_f128_math_`; `//@ [target_feature_]compile-flags: --cfg target_feature="sse3"`.

## Integration points
- Rust compiletest discovers this file under `tests/ui` and interprets its comments as test directives and expected diagnostics.
- Compiletest revisions run the same source under multiple flag sets and compare per-revision annotations.
- The main rustc integration points are cfg predicate parsing, attribute expansion, target cfg population, and recovery diagnostics for inactive code.

## Risks
- Conditional compilation tests are sensitive to target triples, command-line cfg injection, cfg_attr expansion order, and diagnostics recovery after cfg-stripped syntax.
- Target-specific assertions may need compiletest filters or revisions to remain stable across hosts.
- Expected-error annotations couple the test to diagnostic span placement and message categorization.

## Test/build signals
- Compiletest directives present: `ignore-tidy-linelength (target_has_atomic_primitive_alignment below overflows the linelength limit and @ [revision]compile-flags isn't detected by tidy as something to ignore)`; `@ check-fail`; `@ revisions: overflow_checks_ debug_assertions_ ub_checks_ sanitize_`; `@ revisions: sanitizer_cfi_generalize_pointers_ sanitizer_cfi_normalize_integers_`; `@ revisions: proc_macro_ panic_ target_feature_ unix_ windows_ target_abi_`; `@ revisions: target_arch_ target_endian_ target_env_ target_family_ target_os_`; `@ revisions: target_object_format_ target_pointer_width_ target_vendor_`; `@ revisions: target_has_atomic_ target_has_atomic_primitive_alignment_`; `@ revisions: target_has_atomic_load_store_ target_thread_local_ relocation_model_`; `@ revisions: fmt_debug_`; plus 33 more.
- Expected diagnostic annotations: 1; representative annotations include `? ERROR unexpected `--cfg`.
- This research pass was static only; it did not execute rustc or compiletest.
