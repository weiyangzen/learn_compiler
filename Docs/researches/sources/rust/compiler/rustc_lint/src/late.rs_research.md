# Research: sources/rust/compiler/rustc_lint/src/late.rs

## Purpose

`late.rs` implements rustc's late lint execution machinery. Late lints run over HIR after type information is available, and this file provides the visitor that invokes every `LateLintPass` callback, manages lint attributes and parameter environments, combines runtime lint passes, and drives crate-wide and per-module lint execution.

## Important APIs and Data Structures

- `unerased_lint_store`: extracts the concrete `LintStore` from the type-erased session field.
- `LateContextAndPass`: pairs a `LateContext` with a concrete pass and implements `hir_visit::Visitor`.
- `with_lint_attrs`: enters a HIR node's lint attributes, calls attribute callbacks, runs the node visitor body, then calls post-attribute callbacks.
- `with_param_env`: temporarily installs the parameter environment for an owner.
- `RuntimeCombinedLateLintPass`: runtime adapter that fans each late lint callback out to a list of boxed passes.
- `late_lint_mod`, `late_lint_mod_inner`, `late_lint_crate`, and `check_crate`: public and internal drivers for module and whole-crate late linting.

## Control Flow

The visitor implementation wraps most HIR nodes in lint-attribute handling, calls the relevant `check_*` callback, walks children, and then calls `*_post` callbacks where the lint pass trait provides them. It maintains `enclosing_body`, cached typeck results, current generics, and current `param_env` so pass implementations can query local type information correctly.

`late_lint_mod` constructs a `LateContext` for a single module and combines external module late passes with builtin module lints when needed. If no extra module passes exist, it can skip running builtin module lints when every lint in the builtin pass is known not to need running. `late_lint_mod_inner` enters module attributes, calls crate-level callbacks for the root module, and processes the module.

`late_lint_crate` builds the set of whole-crate late passes, filters out passes whose lints are all disabled, always adds `HardwiredLints`, and walks the top-level module. `check_crate` runs crate lints and module lints in parallel with `par_join`, timing both phases.

## Dependencies

The file depends on HIR visitors and nested filtering, `TyCtxt`, `Session`, `LintStore`, `LateContext`, late lint pass objects, `HardwiredLints`, stack growth protection, and parallel execution primitives.

## Integration Points

`lib.rs` reexports `check_crate`, `late_lint_mod`, and `unerased_lint_store`, and installs `lint_mod` as a query provider through `provide`. Individual lint files integrate by implementing `LateLintPass`; the combined-pass macros used in `lib.rs` produce the builtin pass that `late_lint_mod` receives.

## Risks

Ordering and context restoration are critical. A missed restore of `enclosing_body`, cached typeck results, generics, or `param_env` can contaminate later lint callbacks. Attribute scope is lexical and must wrap the right nodes, including nested items. Filtering lints for performance must not skip future-incompat or otherwise required lints. The runtime combined pass deliberately panics for `LintPass::name` and `get_lints`, so it must only be used where those methods are not queried.

## Test/Build Signals

Build signals include successful expansion of `late_lint_methods!`, visitor trait implementation, and provider use from `lib.rs`. Behavioral signals include late lints observing the correct lint attributes, typeck results inside functions and nested bodies, correct crate-versus-module pass execution, safe parallel crate/module execution, and disabled lint filtering that still preserves hardwired and required lints.
