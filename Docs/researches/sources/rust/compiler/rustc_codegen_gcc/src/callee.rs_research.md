# Research: sources/rust/compiler/rustc_codegen_gcc/src/callee.rs

## Purpose

`callee.rs` resolves a Rust `Instance` into a libgccjit `Function`. It is the backend's function-symbol lookup and declaration path for monomorphized functions referenced during codegen.

## Important APIs/Data Structures

- `get_fn(cx, instance) -> Function` is the only exported function.
- `CodegenCx::function_instances` caches `Instance` to `Function` mappings.
- `tcx.symbol_name(instance).name` provides the final symbol.
- `cx.fn_abi_of_instance(instance, ty::List::empty())` computes the GCC-callable ABI.
- `cx.declare_fn(sym, fn_abi)` creates the libgccjit function declaration.
- `attributes::from_fn_attrs` applies Rust codegen attributes to the function.

## Control Flow

`get_fn` first asserts that the instance has no inference variables or escaping bound vars. It computes the symbol name, checks `function_instances`, and returns a cached function if present.

For uncached functions, it computes the function ABI. The path for finding an existing declared value is currently unreachable because `get_declared_value` only stores globals. Otherwise, the context linkage is set to `FunctionType::Extern`, the function is declared, and Rust function attributes are attached.

Under `feature = "master"`, the function also computes whether the referenced function should have hidden visibility. The decision distinguishes generic monomorphizations, local definitions, upstream monomorphizations, sharing generics, reachability, and crate export behavior. If hidden, it adds a GCC visibility attribute. Finally, it caches the function by `Instance`.

## Dependencies

- `CodegenCx` supplies ABI queries, declaration APIs, caches, session access, and the GCC context.
- `crate::attributes` maps Rust codegen attributes onto GCC function attributes.
- `rustc_middle::ty` provides `Instance`, ABI queries, symbol names, and type-visitation checks.
- `gccjit` supplies `Function`, `FunctionType`, and, in master builds, visibility attributes.

## Integration Points

- `CodegenCx::get_fn` delegates to this file through `MiscCodegenMethods`.
- `CodegenCx::get_fn_addr` calls this when a function address is needed and then records the returned address as a normal function pointer.
- Builder call lowering depends on functions declared here being present in `CodegenCx::functions`.
- The predefinition pass in `base.rs` should normally ensure local CGU items are already declared before cross-references occur.

## Risks

- The existing-declared-value branch is unreachable because functions and globals share an incomplete lookup story; mixed symbol lookup can be fragile.
- Function signature mismatches are not repaired here; the commented LLVM bitcast-style handling is not implemented.
- Several visibility and linkage behaviors are marked FIXME, especially for external references.
- Hidden visibility rules are conditional on `feature = "master"`, so non-master builds have less symbol-visibility fidelity.
- The cache key is `Instance`; any caller that bypasses this path can create duplicate declarations with incompatible metadata.

## Test/Build Signals

- Cross-CGU calls should verify that external declarations are emitted with the right ABI and visibility.
- Generic monomorphization tests should vary `share_generics`, local/upstream origin, `#[inline(never)]`, and crate export kind.
- FFI and duplicate C-library declarations should test whether type mismatches cause GCC errors.
- Attribute tests should verify `attributes::from_fn_attrs` effects on declared functions.
