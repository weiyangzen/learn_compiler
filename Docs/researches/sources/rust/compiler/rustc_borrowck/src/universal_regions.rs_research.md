# Research: sources/rust/compiler/rustc_borrowck/src/universal_regions.rs

## Purpose

This file builds and exposes the set of universal regions in scope for a MIR body. Universal regions are the free lifetimes from the body signature and surrounding context that borrow checking treats as named inputs to region inference. The file also classifies those regions, maps rustc `ty::Region` values to internal `RegionVid`s, computes the defining type and unnormalized signature types, and supports diagnostic annotation.

## Important APIs and Data Structures

- `UniversalRegions` stores region indices, the vids for `'static` and the synthetic function-body region, classification boundaries, the defining type, unnormalized input/output types, and optional coroutine yield/resume types.
- `DefiningTy` describes the MIR body kind: closure, coroutine, coroutine closure, function item, const, inline const, or global asm.
- `UniversalRegionIndices` maps source-level region values to `RegionVid`s and records whether an error region was encountered.
- `RegionClassification` distinguishes global, external, and local universal regions.
- `UniversalRegions::new`, `closure_mapping`, `to_region_vid`, `universal_regions_iter`, `named_universal_regions_iter`, `annotate`, and `implicit_region_bound` are the main exposed operations.
- `UniversalRegionsBuilder` computes the defining type, region index map, bound inputs and output, and classification boundaries.

## Control Flow

`UniversalRegions::new` delegates to `UniversalRegionsBuilder::build`. The builder first creates the global `'static` region, computes the `DefiningTy`, and builds indices for early-bound regions. If the MIR body is a type-check child such as a closure, coroutine, or inline const, late-bound regions from enclosing scopes are inserted as external regions. It then computes the body inputs and output, inserts late-bound regions declared on the body's own signature as local regions, replaces bound regions with NLL variables, creates the synthetic function-body region, records classification ranges, and fills coroutine-specific yield/resume fields.

`compute_inputs_and_output` has body-kind-specific logic. Closures add an implicit environment argument and flatten tupled inputs. Coroutines use coroutine self, resume type, and return type. Coroutine closures construct a callable signature that returns the associated coroutine. Function definitions fold signature regions to vids and add an implicit `VaList` argument for C-variadic functions. Consts, inline consts, and global asm produce single-output type lists.

## Dependencies

The file depends on HIR body ownership and definition kinds, type and generic argument APIs, inference context extension methods, MIR return-place metadata, span diagnostics, and compiler symbols. It uses `fold_regions` to replace free and bound regions, `IndexVec`/`FxIndexMap` for mappings, and `NllRegionVariableOrigin`/`RegionCtxt` to allocate and label region variables. It is consumed by borrow-check type checking, liveness, region inference, and closure requirement handling.

## Integration Points

`UniversalRegions` is passed into `type_check::type_check` and through `TypeChecker`. Liveness maps free regions through it, type relating turns `ty::Region` values into `RegionVid`s, and region inference uses classification information to distinguish local constraints from requirements that must be propagated to closure creators. `closure_mapping` connects closure region requirements back to concrete regions at the closure creation site. `annotate` supports `#[rustc_regions]`-style diagnostics.

## Risks

The ordering of region variables is a semantic contract: global, external, then local. Incorrect boundary computation would corrupt classification and closure requirement propagation. Nested bodies require careful treatment of enclosing late-bound regions as external, while the body's own late-bound regions are local. Inline consts need special handling to avoid erased lifetimes from `type_of`. Error regions map to `'static` only as a fallback while tainting the context; callers must clear misleading constraints later. C-variadic implicit `VaList` insertion changes signature arity and ordering.

## Test and Build Signals

Expected coverage comes from NLL and closure/coroutine borrow-check tests, inline const lifetime tests, C-variadic function tests, `#[rustc_regions]` diagnostics, and closure requirement propagation tests. Build failures would surface in `rustc_borrowck`. There are no local unit tests in this file, so classification and mapping regressions are primarily caught by compiler UI tests.
