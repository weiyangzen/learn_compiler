# Research: sources/rust/compiler/rustc_mir_transform/src/lib.rs

## Purpose
`lib.rs` is the orchestration root for `rustc_mir_transform`. It declares MIR transform modules, registers query providers, coordinates MIR phase transitions, handles const-eval-specific rewriting, and defines the ordered pass pipelines from built MIR through optimized runtime MIR.

## Important APIs/Data Structures
- `declare_passes!` imports pass modules and constructs the static `PASS_NAMES` set used by pass-management CLI validation.
- `provide` installs query providers including `mir_built`, `mir_promoted`, `mir_drops_elaborated_and_const_checked`, `mir_for_ctfe`, `optimized_mir`, `check_liveness`, and promoted MIR.
- `take_array<T, const N>` extracts fixed-size argument arrays from boxed slices for intrinsic remapping/lowering.
- `remap_mir_for_const_eval_select` rewrites `const_eval_select` calls depending on const or runtime context.
- `run_analysis_to_runtime_passes`, `run_analysis_cleanup_passes`, `run_runtime_lowering_passes`, `run_runtime_cleanup_passes`, and `run_optimization_passes` define pass order and MIR phase changes.

## Control Flow
Raw MIR is obtained from `tcx.build_mir_inner_impl` in `mir_built`, then early MIR lints and initial simplification run unless the body is a trivial const. `mir_promoted` performs const qualification where needed, computes required consts, promotes temporaries, instruments coverage, and runs the tail-expression drop-order lint.

`mir_drops_elaborated_and_const_checked` ensures borrow checking and liveness, steals promoted MIR, propagates taint from borrowck or well-formedness errors, then calls `run_analysis_to_runtime_passes`. That pipeline performs post-borrowck cleanup, optional live-drop checks, runtime lowering including drop elaboration and known-panics linting, and runtime cleanup including lower-intrinsics. `optimized_mir` remaps `const_eval_select` for runtime, records mentioned items, skips lone unreachable bodies, and runs the main optimization list.

## Dependencies
- Query provider plumbing from `rustc_middle::query` and `Providers`.
- MIR body, phase, statement, terminator, promoted, and source-info types from `rustc_middle::mir`.
- Const-checking, const qualification, and CTFE helpers from `rustc_const_eval`.
- Pass manager traits and wrappers: `MirPass`, `MirLint`, `Lint`, and `WithMinOptLevel`.
- Many sibling transform modules declared by `declare_passes!`.

## Integration Points
- This file is the integration point for all listed files: it declares `jump_threading`, `known_panics_lint`, `large_enums`, `lower_intrinsics`, `lower_slice_len`, `match_branches`, `lint`, `lint_tail_expr_drop_order`, and `liveness`.
- `liveness::check_liveness` is exposed as a query provider and is forced before stealing promoted MIR.
- `lint_tail_expr_drop_order::run_lint` runs after promotion and before promoted fragments are separated.
- `known_panics_lint` runs in runtime lowering; `lower_intrinsics` runs in runtime cleanup; `lower_slice_len`, `match_branches`, `jump_threading`, and `large_enums` run in optimization.
- Public cleanup/inline/simplify modules support external rustc drivers.

## Risks
- Pass ordering is semantically loaded; many comments document required adjacency or phase constraints.
- Query stealing requires careful `ensure_done` calls to avoid using stolen MIR.
- Const and runtime `const_eval_select` remapping must preserve argument order and call metadata.
- Tainted bodies must short-circuit enough work to avoid misleading diagnostics or ICEs.
- Optimization suppression for `#[optimize(no)]` must be honored through pass-manager settings.

## Test/Build Signals
- Compiler query tests and rustc bootstrap should verify provider wiring and pass-name declarations.
- MIR phase assertions in `run_analysis_to_runtime_passes` check phase transitions.
- MIR dump phase-change output is produced around raw/build/promote/optimization transitions.
- Optimization tests depend on the exact pass order in `run_optimization_passes`.
- CTFE tests should cover `const_eval_select` remapping for const and non-const contexts.
