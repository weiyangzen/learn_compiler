# Research: sources/rust/compiler/rustc_builtin_macros/src/derive.rs

## Purpose
Implements parsing and resolution of `#[derive(...)]` attributes before individual derive expanders run.

## Important APIs/Data Structures
- `Expander { is_const }` implements `MultiItemModifier`.
- `DeriveResolution` entries are passed to the resolver.
- `dummy_annotatable` provides a cheap placeholder until cfg-evaluated item clones are needed.
- Diagnostic helpers validate derive targets, literals, and path arguments.

## Control flow
Expansion first rejects non-struct/enum/union targets to avoid follow-up errors. It then asks the resolver to resolve derives, validating attribute shape and collecting derive paths from list meta items. Literals such as `#[derive("Debug")]` and path arguments such as `Debug(foo)` are diagnosed but recovered as paths when possible. If there are derive resolutions, the first gets a cfg-evaluated clone of the item and the rest clone that result. Indeterminate resolution retries expansion.

## Dependencies
Uses rustc AST meta items, `validate_attr`, `DeriveResolution`, `MultiItemModifier`, `cfg_eval`, rustc `Session`, feature state, and local diagnostics.

## Integration points
This is the front door for derive expansion. It coordinates with name resolution for builtin and procedural derives, with `cfg_eval` for early cfg stripping, and with downstream derive implementations through the resolver's extension mechanism.

## Risks
Wrong target filtering could pass invalid annotatables to derive macros. cfg evaluation is intentionally delayed until at least one derive exists to avoid cloning overhead. Resolution retry behavior is important for derives introduced by macros or not yet known.

## Test/build signals
Tests should cover bad targets, literal derive arguments, derive paths with illegal arguments, cfg/cfg_attr inside derive inputs, const derive mode, resolver indeterminacy, and multiple derives sharing one cfg-evaluated item.
