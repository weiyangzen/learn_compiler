# Research: sources/rust/compiler/rustc_resolve/src/lib.rs

## Purpose

`lib.rs` is the central implementation file for `rustc_resolve`. It defines the resolver's shared data model, owns the `Resolver` state machine, creates module and declaration arenas, drives whole-crate resolution, and exports final resolver outputs to later compiler phases. The file coordinates early import and macro resolution with late name, lifetime, trait, visibility, rustdoc-link, and diagnostic resolution.

## Important APIs and Data Structures

- `Resolver<'ra, 'tcx>` is the main state object. It stores module graphs, extern prelude entries, import queues, node-to-resolution maps, macro tables, privacy and ambiguity diagnostics, effective visibilities, rustdoc link maps, and AST-lowering output tables.
- `ResolverOutputs<'tcx>` packages `ResolverGlobalCtxt` and `ResolverAstLowering` for downstream compiler queries and AST lowering.
- `ResolverArenas<'ra>` owns arena storage for modules, imports, name resolutions, AST paths, macro extensions, and dropless declarations.
- `ModuleData`, `Module`, `LocalModule`, and `ExternModule` model the resolver module graph. "Module" here includes crate roots, `mod` items, blocks, traits, and enums.
- `DeclData`, `Decl`, and `DeclKind` model definitions and import aliases, including ambiguity metadata, visibility, parent modules, and reexport chains.
- `Scope`, `ScopeSet`, and `ParentScope` describe where early names and macros are looked up, including module scopes, macro-rules scopes, builtins, preludes, tools, and extern prelude entries.
- `PathResult`, `Segment`, `Finalize`, and `Stage` carry path-resolution results and finalization context.
- `CmResolver`, `CmCell`, and `CmRefCell` enforce "conditionally mutable" resolver access during speculative resolution.

## Control Flow

`Resolver::new` builds the crate root module, empty no-prelude module, root owner data, extern prelude, builtin type and attribute declarations, registered tool declarations, dummy macro extensions, and root invocation parent scope. Macro expansion and definition collection then fill module maps and pending imports through sibling modules.

`resolve_crate` is the main end-of-crate pipeline: finalize imports, compute effective visibilities, lint reexports, finalize macro resolutions, run late resolution, resolve `main`, check unused items/imports/macros, report delayed errors, and postprocess crate metadata. After this, it freezes the cstore to prevent later mutation.

Path and scope lookup use `resolutions`, `resolution`, and `resolution_or_default` to lazily populate external modules and access per-module `NameResolution` cells. Uses are recorded through `record_use` and `record_use_inner`, which also propagate through import chains, populate glob maps, mark used imports, and record ambiguity diagnostics.

Owner-specific tables are swapped in and out with `with_owner` and `with_owner_tables`, letting resolver visitors work on a single HIR owner while preserving all completed owner data.

## Dependencies

This file depends on most compiler front-end crates: `rustc_ast`, `rustc_expand`, `rustc_hir`, `rustc_middle`, `rustc_metadata`, `rustc_session`, `rustc_span`, `rustc_errors`, `rustc_feature`, `rustc_arena`, `rustc_data_structures`, and `rustc_target`-level concepts exposed through `rustc_middle`. Local modules provide import resolution, diagnostics, late resolution, effective visibility computation, macro integration, definition collection, and rustdoc helpers.

## Integration Points

`provide` installs the `registered_tools` query provider. `Resolver::into_outputs` is the handoff to AST lowering, HIR, metadata, privacy, linting, trait lookup, and rustdoc. `Resolver::resolve_rustdoc_path` is a recoverable path resolver used by rustdoc-link resolution. The cstore methods connect name resolution to crate metadata and extern-prelude processing. Macro expansion calls into this state through the `ResolverExpand` implementation in `macros.rs`.

## Risks

The resolver is mutation-heavy and uses arena-interned identity, `Cell`/`RefCell` wrappers, and lazy external-module population; accidental mutation during speculative resolution can make diagnostics or macro expansion order dependent. Hygiene keys use normalized macro 2.0 contexts, while diagnostics still need original spans, so changing `IdentKey` handling can break macro scoping. Import and glob ambiguity handling must preserve historical compatibility lints and avoid duplicate diagnostics. `resolve_crate_root`, `$crate`, extern-prelude lazy loading, and reexport-chain use recording are especially sensitive because they affect cross-crate and macro-expanded code.

## Test and Build Signals

Strong build signals are successful `rustc_resolve` compilation and passing resolver UI tests for imports, glob ambiguity, extern prelude, `$crate`, macro hygiene, visibility, traits in scope, `main`, and unused imports/macros. Runtime/query signals include stable `ResolverOutputs`, no delayed bugs from inconsistent macro resolution, correct rustdoc link maps, cstore freezing after resolution, and no `RefCell` or speculative-mutation panics.
