# Research: sources/rust/compiler/rustc_ty_utils/src/lib.rs

## Purpose

`lib.rs` is the crate root for `rustc_ty_utils`, a collection of unstable compiler query providers and type utilities. It declares crate feature gates, module structure, and a single `provide` function that registers this crate's query providers into `rustc_middle::query::Providers`.

## Important APIs and Data Structures

- `pub fn provide(providers: &mut Providers)` is the crate-level registration entry.
- Private modules include `abi`, `assoc`, `common_traits`, `consts`, `errors`, `implied_bounds`, `instance`, `layout`, `needs_drop`, `nested_bodies`, `opaque_types`, `representability`, `structural_match`, and `ty`.
- `sig_types` is public within the crate boundary for reusable signature walking helpers.

## Control Flow

There is no runtime algorithm beyond provider registration. `provide` calls each submodule's `provide` in a fixed sequence so every module can override or populate entries in `Providers`.

## Dependencies

The file depends only on `rustc_middle::query::Providers` directly, plus the declared sibling modules. It enables compiler-only feature gates such as `associated_type_defaults`, `deref_patterns`, `iterator_try_collect`, and `never_type`.

## Integration Points

The compiler driver or query setup code calls this crate's `provide` to install type utility queries. Every listed submodule integrates through this root registration path.

## Risks

Provider ordering can matter when multiple modules write related entries or rely on already-installed providers. Adding a module without registering its provider leaves queries unavailable. Removing or changing unstable features can break this internal crate before logic is reached.

## Test and Build Signals

The key signal is that `rustc_ty_utils` compiles and all expected query providers are present during compiler bootstrap. Query lookup failures or missing-provider ICEs would indicate registration issues.
