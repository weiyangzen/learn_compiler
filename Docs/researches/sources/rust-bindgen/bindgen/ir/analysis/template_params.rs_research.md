# Research: sources/rust-bindgen/bindgen/ir/analysis/template_params.rs

## Purpose

This file determines which C++ template type parameters are actually used by each IR item. Bindgen needs this because Rust rejects unused generic parameters in type aliases, and blindly adding `PhantomData` is not always ergonomic or sufficient for aliases.

## Important APIs/Data Structures

- `UsedTemplateParameters<'ctx>` implements `MonotoneFramework<Node = ItemId, Output = HashMap<ItemId, ItemSet>>`.
- `used: HashMap<ItemId, Option<ItemSet>>` stores the current used-parameter set; `Option` enables temporarily moving one set out while inspecting others.
- `dependencies` is a custom reversed dependency graph that includes allowlisted items and reachable blocklisted items.
- `allowlisted_items` records the original allowlist excluding reachable blocklisted items so template instantiations can distinguish allowlisted and blocklisted definitions.

## Control Flow

`new` computes the transitive closure of allowlisted items, initializes `used` and dependencies for all reachable items, records reverse trace edges, and adds extra dependencies from template-instantiation arguments to corresponding template parameters. The initial worklist is the same reachable closure.

`constrain` takes the current item's set out of the map, records its original size, then handles three cases. A `TypeParam` uses itself. A template instantiation uses each argument only when the corresponding template definition parameter is used; if the template definition is blocklisted, it conservatively uses all argument usage. All other items join usage from successor items over carefully selected edge kinds. The set is reinserted and a changed result is reported only if the set grew.

## Dependencies

The analysis depends on `BindgenContext`, `ItemId`, `Item`, `ItemSet`, `TemplateInstantiation`, `TemplateParameters`, traversal `Trace`/`EdgeKind`, `TypeKind`, and local `HashMap`/`HashSet`.

## Integration Points

Codegen uses these results to omit unused generic parameters from generated aliases and types while preserving parameters that truly flow into fields, bases, function pointer aliases, and template arguments. The analysis is intentionally aware of blocklisted reachable items because their definitions are not generated but their template arguments can affect generated uses.

## Risks

- Edge filtering is central to correctness. Including template declaration edges would falsely mark every parameter used, while including method-only use would generate bindings for uncallable monomorphized C++ methods.
- The temporary `Option<ItemSet>` invariant is subtle; every path through `constrain` must restore `Some`.
- Instantiation argument/parameter matching uses `zip`, so mismatched lengths are ignored beyond the shorter side.
- Blocklisted template definitions are conservative and may keep more generic parameters than strictly necessary.

## Test/Build Signals

No local tests are present. The file references template-parameter usage header tests in comments; relevant validation includes generated bindings for template aliases, nested templates, blocklisted templates, method-only parameter use, inner types/vars, and aliases of function pointers using template parameters.
