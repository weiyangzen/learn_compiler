# Research: sources/rust/compiler/rustc_expand/src/lib.rs

## Purpose

`lib.rs` is the crate root for `rustc_expand`. It declares required unstable compiler features, wires internal and public modules, re-exports the macro_rules entry points needed by other compiler crates, and registers the query provider for derive macro expansion.

## Important APIs/Data Structures

- Crate feature gates include internal compiler and proc-macro features such as `proc_macro_diagnostic`, `proc_macro_internals`, and `macro_metavar_expr`.
- Private modules: `build`, `errors`, `mbe`, `placeholders`, `proc_macro_server`, and `stats`.
- Public modules: `base`, `config`, `expand`, `module`, and `proc_macro`.
- Public re-exports: `MacroRulesMacroExpander` and `compile_declarative_macro` from `mbe::macro_rules`.
- `provide(providers: &mut rustc_middle::query::Providers)` installs `proc_macro::provide_derive_macro_expansion` into the query provider table.

## Control Flow

At compile time, this crate root enables the unstable language and library features used internally by `rustc_expand`. Module declarations determine visibility: implementation helpers stay crate-private, while core expansion, configuration, module, base, and proc-macro APIs are exposed to other compiler crates.

Consumers that need macro_rules support import the re-exported `MacroRulesMacroExpander` and `compile_declarative_macro` rather than reaching into the private `mbe` module. Query setup calls `provide()`, which mutates the global providers table so the compiler query system can expand derives through `proc_macro`.

## Dependencies

`lib.rs` depends on local modules and on `rustc_middle::query::Providers` for provider registration. The actual provider implementation is in the public `proc_macro` module, while macro_rules re-exports originate from the private `mbe` module.

## Integration Points

- Other compiler crates enter expansion through public modules such as `base`, `config`, `expand`, `module`, and `proc_macro`.
- Resolver and expansion setup use the re-exported macro_rules compiler/expander.
- The compiler query system integrates through `provide()`, specifically for derive macro expansion.
- Tidy tooling is signaled by the `tidy-alphabetical-start` and `tidy-alphabetical-end` comments around feature declarations.

## Risks

- Changing module visibility is a public compiler-internal API change and can break crates that depend on `rustc_expand`.
- Removing or reordering feature gates without updating code that depends on unstable features can break the crate build.
- The `provide()` function has a narrow but important role; forgetting to register derive macro expansion would break proc-macro derive queries.
- Re-export changes for macro_rules support can force downstream import churn.

## Test/Build Signals

- A full compiler build validates feature declarations, module visibility, and provider wiring.
- Query provider tests or proc-macro derive UI tests validate that `derive_macro_expansion` is registered.
- Tidy checks validate alphabetical feature ordering within the tidy markers.
- Downstream compile failures in resolver, metadata, or proc-macro crates can indicate accidental API visibility changes.
