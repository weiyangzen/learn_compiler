# Research: sources/rust/compiler/rustc_middle/src/ty/print/mod.rs

## Purpose

This module defines the high-level printing abstraction for user-facing Rust type-system entities. It owns the generic `Print<P>` and `Printer<'tcx>` traits, reexports the detailed `pretty` implementation, and provides default path-printing algorithms shared by concrete printers such as `FmtPrinter`. It is the bridge from compiler entities like `DefId`, `Ty`, `Region`, `Const`, trait objects, and instances into textual or path-like representations.

The file deliberately separates the general printing protocol from the string-backed pretty-printer. Implementors can build different representations, but most default control flow for definition paths, impl paths, generic args, and qualified paths is here.

## Important APIs and Data Structures

- `PrintError = std::fmt::Error` is the common formatting error type.
- `Print<P>` is a small trait implemented by printable compiler entities.
- `Printer<'tcx>` is the main abstraction. It exposes required methods for `tcx`, regions, types, dyn existentials, consts, crate names, simple paths, impl paths, generic args, and qualified paths.
- `Printer::default_print_def_path` recursively renders `DefPathData` with special handling for crate roots, impls, closures, synthetic coroutine bodies, anonymous consts, and own generic arguments.
- `Printer::default_print_impl_path` chooses between module-qualified impl paths and qualified type/trait syntax.
- `characteristic_def_id_of_type` and its cached helper find a representative `DefId` for a type, used by impl path heuristics.
- `Print` impls delegate `Region`, `Ty`, dyn existential predicate lists, `Const`, and `Instance` printing to the active printer.
- `IrPrint` for `TyCtxt` connects the middle printer to the generic `rustc_type_ir::ir_print` interface.

## Control Flow

`default_print_def_path` starts from a `DefId`, retrieves its def key, and dispatches by `DefPathData`. Crate roots print as crate names, impl segments delegate to `print_impl_path`, and ordinary definitions recursively print their parent before appending the final segment. When generic args are present, it slices parent args according to the current item's generics, suppresses internal closure/coroutine/anon-const generics where appropriate, and prints own generic args only when they are meaningful. It may trait-qualify a parent when printing associated items under a self-typed parent.

`default_print_impl_path` computes instantiated `self_ty` and optional trait ref if enough args are available, otherwise identity-instantiates the impl for nested items. It then decides whether the impl lives in the same module as the self type or trait. Co-located impls print as qualified syntax like `<Self as Trait>`, while non-co-located impls include the parent path to disambiguate.

`characteristic_def_id_of_type_cached` recursively descends through ADTs, dyn principals, arrays/slices/patterns, raw pointers, references, tuples, function/coroutine/closure-like types, and foreign types to identify a representative definition. It tracks visited tuple element types with `SsoHashSet` to avoid pathological repeated traversal.

`Print` for `ty::Instance` first prints the instance def path and args, then appends human-readable suffixes for shims, intrinsics, virtual calls, drop glue, clone shims, async drop glue, and related `InstanceKind` variants.

## Dependencies

The module depends on HIR definition metadata (`DefPathData`, `DisambiguatedDefPathData`, `Namespace`, `DefId`, `CrateNum`), data-structure helpers (`FxHashSet`, `SsoHashSet`), tracing, and the core `ty` model. It reexports `pretty.rs`, so downstream users usually import printer helpers from this module. It also depends on `super::Lift` to lift generic `ir_print` values into the active `TyCtxt`.

## Integration Points

This is the common path used by diagnostics, debug output, `Display` impls, `TyCtxt::def_path_str*`, and type-ir printing. The default path logic integrates with `TyCtxt` queries such as `def_key`, `generics_of`, `type_of`, `impl_opt_trait_ref`, `coroutine_kind`, and `parent`. It also integrates with `pretty.rs`, where `FmtPrinter` implements the required `Printer` methods and adds user-facing formatting policy.

`IrPrint` allows generic type-ir code to ask `TyCtxt` to render lifted values through `FmtPrinter`, which keeps `rustc_type_ir` debug/display output aligned with middle-layer pretty printing.

## Risks

The path-printer contains many special cases for closures, coroutine closures, synthetic coroutine bodies, anon consts, and impl-associated items. Missing a new `DefPathData` or generics shape can produce misleading diagnostics, recursive queries, or invalid-looking paths. The impl path heuristic is intentionally approximate; changes to `characteristic_def_id_of_type` can affect diagnostic readability and stability. `InstanceKind` suffixes must be updated when new runtime shim variants are added, or instance formatting will become incomplete.

## Test and Build Signals

Expected coverage comes from compiler UI tests that assert diagnostics involving type paths, impl paths, associated items, trait objects, closure/coroutine paths, and monomorphized instance names. Build failures will catch missing `InstanceKind` or `TyKind` variants due to exhaustive matches. Query-cycle and diagnostic-path tests can reveal regressions in path recursion or generic arg slicing.
