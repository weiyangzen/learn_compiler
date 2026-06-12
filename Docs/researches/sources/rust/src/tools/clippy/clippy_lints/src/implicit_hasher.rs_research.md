# Research: sources/rust/src/tools/clippy/clippy_lints/src/implicit_hasher.rs

## Purpose
This file implements `IMPLICIT_HASHER`, warning on public APIs and impls that use `HashMap<K, V>` or `HashSet<T>` without exposing the hasher type parameter, thereby forcing the default hasher.

## Important APIs/Data Structures
`ImplicitHasher` is a late lint pass. `ImplicitHasherType` records detected `HashMap`/`HashSet` HIR types, their spans, lowered `Ty`, and type-argument snippets. `ImplicitHasherTypeVisitor` finds target types in signatures/self types. `ImplicitHasherConstructorVisitor` finds default-hasher constructors inside bodies and accumulates extra replacement suggestions in a `BTreeMap`.

## Control Flow
`check_item` only processes exported items. For public impl blocks, it searches the self type for hash containers with missing hasher parameters, computes where to insert a generic `S: BuildHasher` parameter, scans impl items for `HashMap::new`/`with_capacity` or `HashSet` equivalents, and emits multipart suggestions. Public functions are checked similarly for input parameter types and body constructors. Constructor suggestions add a `Default` bound when needed.

## Dependencies
The module depends on HIR visitors, type lowering, diagnostic names for `HashMap`/`HashSet`, source-map range manipulation, snippets, typeck results for constructor expression types, and nested body traversal.

## Integration Points
This standalone pass is configured as a pedantic Clippy lint. It touches both public API signatures and constructor expressions so the suggested generic hasher can be instantiated in body code.

## Risks
Suggestions are marked `MaybeIncorrect` because generalizing public APIs can require downstream type changes and constructor rewrites can be incomplete. Source range computation around `impl` and `fn` syntax is text-sensitive. The lint intentionally limits itself to public items.

## Test/Build Signals
Tests should cover public/private functions, impl self types, existing generics, empty generics, constructors `new` and `with_capacity`, non-default hasher forms, type aliases, macros, and cases requiring `Default` on the new hasher parameter.
