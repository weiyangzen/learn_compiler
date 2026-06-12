# Research: sources/rust/compiler/rustc_lint/src/lib.rs

## Purpose

`lib.rs` is the crate root for `rustc_lint`. It declares lint modules, imports pass types, reexports the public lint API used by other compiler crates, installs query providers, defines combined builtin early and late lint passes, creates the `LintStore`, registers builtin lint groups, renamed and removed lint names, and conditionally registers rustc-internal lints.

## Important APIs and Data Structures

- Module declarations cover builtin lints, early/late framework files, lint diagnostics, and all individual lint pass modules.
- Public reexports include `EarlyContext`, `LateContext`, `LintContext`, `LintStore`, `EarlyLintPass`, `LateLintPass`, `Lint`, `LintId`, `LintPass`, `LintVec`, `Level`, `check_crate`, `late_lint_mod`, and `LintLevelsBuilder`.
- `provide`: installs providers from `levels`, `expect`, and `foreign_modules`, and sets the `lint_mod` provider.
- `lint_mod`: runs module late lints with `BuiltinCombinedModuleLateLintPass`.
- Combined pass declarations build `BuiltinCombinedPreExpansionLintPass`, `BuiltinCombinedEarlyLintPass`, and `BuiltinCombinedModuleLateLintPass`.
- `new_lint_store`, `register_builtins`, and `register_internals`: construct and populate lint metadata and pass registrations.

## Control Flow

At provider setup time, `provide` delegates to submodules and installs `lint_mod`. During lint-store construction, `new_lint_store` always calls `register_builtins` and calls `register_internals` only when requested.

`register_builtins` registers lints from the combined pre-expansion, early, and module-late passes, plus foreign-module and hardwired lints. It then defines groups such as `nonstandard_style`, `unused`, `let_underscore`, `rust_2018_idioms`, `keyword_idents`, `refining_impl_trait`, `deprecated_safe`, and `unknown_or_malformed_diagnostic_attributes`. It also records many renamed, ignored, and removed lint names so old names produce deliberate diagnostics or compatibility behavior.

The combined late pass list is the main integration point for the requested lint files: it includes `InvalidFromUtf8`, `LetUnderscore`, `InteriorMutableConsts`, `ImplTraitOvercaptures`, `IfLetRescope::default()`, and `LifetimeSyntax`, among many others. `register_internals` separately registers internal lint passes and the `rustc::internal` group.

## Dependencies

The file depends on every lint module it imports, combined-pass macros, HIR module ids, middle query providers, `TyCtxt`, rustc session lint types, and the local `context`, `early`, `late`, `levels`, and `passes` modules.

## Integration Points

Other compiler crates use this crate through the public reexports and query providers. `late.rs` supplies the execution engine for `lint_mod` and `check_crate`; `levels.rs` supplies lint-level providers; individual lint modules supply pass structs and lint declarations; `internal.rs` contributes only when internal lints are enabled.

## Risks

Registration order and completeness matter. A declared lint that is not registered cannot be controlled or emitted normally. Incorrect grouping changes user-facing lint controls. Renamed and removed lint entries preserve compatibility and diagnostics, so changes can affect command-line and attribute behavior. The builtin late pass list also controls which lints run as module lints rather than whole-crate or external passes.

## Test/Build Signals

Build signals include successful crate compilation, macro expansion for combined lint passes, and provider linking. Behavioral signals include all builtin lint names being discoverable in `LintStore`, lint groups resolving to the intended members, renamed and removed lint names producing expected diagnostics, internal lints registering only when enabled, and `lint_mod` invoking the combined module late pass.
