# Research: sources/rust/src/tools/rust-analyzer/crates/hir-ty/src/db.rs

## Purpose
`db.rs` defines the `HirDatabase` Salsa query group for rust-analyzer's type-related layer. It is the central query surface for MIR lowering, borrow checking, const evaluation, layout computation, type lowering, callable signatures, trait environments, generic defaults, type alias bounds, and variance.

## Important APIs/Data Structures
- `HirDatabase` extends `DefDatabase` and exposes transparent or invoked Salsa queries such as `mir_body`, `borrowck`, `const_eval`, `layout_of_ty`, `ty`, `value_ty`, `field_types`, `callable_item_signature`, `trait_environment`, and `variances_of`.
- Interned IDs include `InternedLifetimeParamId`, `InternedConstParamId`, `InternedOpaqueTyId`, `InternedClosureId`, `InternedCoroutineId`, `InternedCoroutineClosureId`, and `AnonConstId`.
- `InternedClosure` records the owning infer body, expression id, and closure kind shared by closure-like interned IDs.
- `AnonConstLoc` captures anonymous const expressions in signatures, including owner, root expression, lowered type, and whether owner generic params may be used.
- `GeneralConstId` abstracts over named constants, statics, and anonymous consts for const evaluation and display paths.

## Control Flow
Most query methods are declarations wired to implementation functions with `#[salsa::invoke]`; transparent wrappers convert cached `Result` references into borrowed success values or cloned errors. MIR and borrowck queries forward into `crate::mir`, const evaluation into `crate::consteval`, layout into `crate::layout`, type lowering into `crate::lower`, and variance into `crate::variance`.

Closure, coroutine, and coroutine-closure constructors perform debug-only validation against the owner's `ExpressionStore` before interning the location. `AnonConstId::all_from_signature` gathers anonymous constants defined by the generic default, predicate, const-param-type, impl, alias, callable, const, and static signature-lowering queries applicable to a `GenericDefId`.

## Dependencies
- `hir_def` supplies definition IDs, expression stores, resolvers, signatures, modules, and layout data.
- `base_db` supplies crate identity and target layout loading errors.
- `salsa` and `salsa_macros` provide query-group and interning infrastructure.
- `next_solver` types carry lowered types, binders, trait refs, generic args, param environments, allocations, and variances.
- Internal modules named by query invocations include consteval, dyn compatibility, layout, lower, method resolution, MIR, and variance.

## Integration Points
- Other `hir-ty` code depends on `HirDatabase` as the common type and inference query interface.
- `GeneralConstId` is used wherever const-like definitions need uniform naming, generic-def lookup, or evaluation identity.
- Interned closure IDs bridge expression-store closures to MIR, type inference, and display code.
- Type-lowering queries with diagnostics are also the source for anonymous const discovery in signatures.

## Risks
- Transparent wrappers clone errors; callers must not rely on unique error object identity.
- Debug assertions in interned closure constructors catch wrong closure-kind interning only in debug builds.
- Cyclic const discriminant and layout queries rely on explicit cycle handlers; new recursive queries need equivalent handling.
- `AnonConstId::all_from_signature` must stay synchronized with all signature-lowering locations that can define anonymous consts.
- `GeneralConstId::name` uses current-edition display for named constants/statics and a synthetic name for anonymous consts, so it is diagnostic-oriented rather than a source identity.

## Test/Build Signals
- The local `hir_database_is_dyn_compatible` test asserts that `HirDatabase` remains object-safe.
- Build failures in this file usually indicate query signature drift with invoked implementations or stored/interner type mismatches.
- Debug builds can catch incorrect closure/coroutine interning through the constructor assertions.
- Anonymous const coverage is signaled by successful lowering of generic defaults, predicates, const params, impls, aliases, callables, consts, and statics through the listed diagnostic queries.
