# Research: sources/rust/compiler/rustc_parse/src/parser/ty.rs

## Purpose
This file implements Rust type parsing for `rustc_parse`. It turns token sequences into AST `TyKind` values, including primitive types, paths, references, raw pointers, arrays, slices, tuples, function pointer types, trait objects, `impl Trait`, bounds, higher-ranked binders, and recovery forms for common type syntax mistakes.

## Important APIs/Data Structures
- `Parser::parse_ty`, `parse_ty_for_param`, `parse_ty_no_plus`, `parse_as_cast_ty`, `parse_ret_ty`, and `parse_ty_common` are the main type parsing entry points.
- `AllowPlus`, `AllowCVariadic`, `RecoverQPath`, `RecoverQuestionMark`, and `RecoverReturnSign` parameterize grammar restrictions and recovery behavior.
- AST outputs include `Ty`, `TyKind`, `FnPtrTy`, `FnRetTy`, `MutTy`, `GenericBound`, `GenericBounds`, `PolyTraitRef`, `GenericParam`, `Lifetime`, and `PreciseCapturingArg`.
- Bound-related APIs include `parse_generic_bounds`, `parse_generic_bound`, `parse_trait_bound`, `parse_trait_bound_modifiers`, `parse_bound_constness`, and `parse_higher_ranked_binder`.
- Recovery helpers cover bad `+` precedence, missing `&` in reference types, C-style raw pointer syntax, malformed array separators, `fn` keyword in trait bounds, `Fn<'a>(...)` HRTB migration, and misplaced `dyn` or `impl`.

## Control Flow
`parse_ty` handles top-level invalid C variadics, then calls `parse_ty_common` under `ensure_sufficient_stack`. `parse_ty_common` first handles attributes on types and macro metavariable type sequences, then dispatches by current token: parentheses, `!`, raw pointers, arrays, references, `typeof`, builtin types, `_`, function pointer front matter, `for<...>` binders, `impl`, `dyn`, qualified paths, path-starting types, bare trait objects, C variadics, and unsafe binders. After constructing a `Ty`, it performs configured recovery for bad plus usage, question marks, and qpaths.

Function return parsing is split into `parse_ret_ty`, which recognizes `->` and optionally recovers `=>` or `:`. Function pointer parsing consumes front matter, recovers invalid generics, and reuses function declaration parsing. Generic bounds are parsed in a loop that accepts real bound starts and some recovery starts; each bound can be a lifetime bound, `use<...>` precise capture list, or trait bound with modifiers and optional higher-ranked binders.

## Dependencies
The file depends heavily on `rustc_ast` type and bound structures, token kinds from `rustc_ast::token`, diagnostics from `rustc_errors` and `crate::errors`, span symbols from `rustc_span`, parser infrastructure from sibling modules, and `thin_vec`. It also gates unstable syntax through `psess.gated_spans`.

## Integration Points
This module is the parser-side producer of AST type nodes consumed by later AST validation, HIR lowering, type checking, trait selection, and diagnostics. It integrates with item parsing for function declarations, generics parsing for HRTBs and function pointer recovery, path parsing for type paths and qpaths, expression parsing for array lengths and `typeof`, and macro interpolation recovery for type metavariables.

## Risks
Most complexity is in ambiguity and recovery. `+` can mean trait-object bounds or expression addition depending on context; colon recovery for returns can conflict with where clauses; Rust 2015 `dyn` is contextual and compatibility-sensitive; and recovery paths must avoid consuming tokens that belong to later grammar. Feature gates such as `unsafe_binders`, `view_types`, `pin_ergonomics`, `async_trait_bounds`, `negative_bounds`, and `const_trait_impl` mean parsing can accept syntax that later phases restrict. Deep type nesting is explicitly protected by `ensure_sufficient_stack`.

## Test/Build Signals
Build signals are successful compilation of parser entry points and diagnostics. Behavioral signals should come from parser and UI tests covering type grammar, malformed types, function pointers, trait objects, bounds, HRTBs, arrays, raw pointers, `dyn` edition behavior, and recovery suggestions.
