# Research: sources/rust/src/tools/tidy/src/target_specific_tests.rs

## Purpose

`target_specific_tests.rs` ensures tests that pass `--target` also declare the required LLVM components through `needs-llvm-components:` headers.

## Important APIs and Data Structures

The public API is `check(tests_path, tidy_ctx)`. `RevisionInfo` tracks per-revision `target_arch` and `llvm_components`. Constants identify `needs-llvm-components:` and `compile-flags:` headers. `arch_to_llvm_component` maps Rust target architecture names to LLVM component names.

## Control Flow

The check walks Rust tests, skipping files with `// ignore-tidy-target-specific-tests`. It uses `iter_header` to collect revisioned and unrevisioned `compile-flags` and `needs-llvm-components` directives. It extracts target architecture from `--target`, handles template targets like `{{...}}` as unknown architecture, skips run-make directories where revisions are unsupported, and emits errors for missing, unnecessary, or incomplete LLVM component declarations.

## Dependencies

It depends on `crate::iter_header`, `crate::walk::filter_not_rust`, `BTreeMap`, and tidy diagnostics. It also depends on compiletest header conventions and target triple syntax.

## Integration Points

`main.rs` runs this early against the full `tests` tree. It integrates test metadata with the LLVM component availability model used by CI and compiletest.

## Risks

The architecture mapping is approximate by design. Complex `--target` forms, multi-flag lines, or future target naming conventions can cause false positives or malformed-target diagnostics. Run-make tests are skipped due to revision limitations.

## Test and Build Signals

`x test tidy` reports per-file and per-revision messages recommending the needed `needs-llvm-components:` directive.
