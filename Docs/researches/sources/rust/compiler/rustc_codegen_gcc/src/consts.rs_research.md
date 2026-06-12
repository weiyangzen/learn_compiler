# Research: sources/rust/compiler/rustc_codegen_gcc/src/consts.rs

## Purpose

`consts.rs` lowers Rust static items and constant allocations into libgccjit globals and initializer values. It implements `StaticCodegenMethods` for `CodegenCx`, handles constant deduplication, static symbol declaration, alignment, TLS, readonly flags, and external/import linkage.

## Important APIs/Data Structures

- `const_alloc_to_gcc(cx, alloc)` caches converted allocations after normalizing alignment for cache keys.
- `const_alloc_to_gcc_uncached(cx, alloc)` builds a packed struct of byte chunks and relocation pointer values.
- `StaticCodegenMethods::static_addr_of` creates or reuses private const globals.
- `StaticCodegenMethods::codegen_static` emits an initializer for a Rust static definition.
- `CodegenCx::static_addr_of_mut`, `get_static`, and `get_static_inner` resolve mutable const storage and named statics.
- `check_and_apply_linkage` handles imported statics and `import_linkage`.
- `set_global_alignment` applies Rust and target minimum global alignment.

## Control Flow

Constant allocation lowering iterates allocation provenance relocations in offset order. Plain byte ranges before and after relocations become byte-array constants; relocation ranges become pointer scalars via `scalar_to_backend`. The resulting elements are packed into a struct constructor. `const_alloc_to_gcc` caches these converted rvalues using an allocation clone with alignment forced to `Align::MAX`.

`static_addr_of` converts an immutable allocation, checks whether the same constant rvalue already has a global address, possibly raises the existing global's alignment, otherwise creates a private global through `static_addr_of_mut`, marks it readonly in master builds, and caches the address.

`codegen_static` evaluates the static initializer, gets or declares the target global, applies alignment, writes the initializer, marks immutable data readonly where available, handles TLS-specific target issues, and registers compiler/linker-used globals. `get_static_inner` resolves a `DefId` to a global declaration, choosing local imported declarations for local non-foreign statics and `check_and_apply_linkage` for foreign/upstream cases.

## Dependencies

- `common.rs` supplies byte constants, scalar pointer lowering, and pointer casts.
- `base::global_linkage_to_gcc` maps Rust linkage to GCC global linkage.
- `type_of::LayoutGccExt` maps static layouts to GCC types.
- rustc interpreter APIs evaluate statics and expose allocation provenance.
- rustc codegen attributes provide TLS, `#[used]`, `#[link_section]`, import linkage, and visibility information.

## Integration Points

- `Builder::get_static` forwards MIR static references to `CodegenCx::get_static`.
- `common::scalar_to_backend` calls `static_addr_of`, `static_addr_of_mut`, and `get_static` for pointer constants.
- `declare.rs` stores global addresses in `CodegenCx::globals`, which `get_static_inner` consults for duplicate symbols.
- Used globals/functions should integrate with object-retention mechanisms, but global support is currently a FIXME.

## Risks

- Boolean static storage has an `unimplemented!()` path when an initializer has `i1` type.
- Darwin TLS and wasm custom-section handling contain `unimplemented!()` placeholders.
- `add_used_global` is a no-op, so `#[used]` globals may not be retained correctly.
- Link sections are mostly not applied after static initialization except during declaration paths.
- Several imported linkage kinds rely on `base::global_linkage_to_gcc`, which itself has unimplemented cases.
- Undefined bytes are inspected and emitted as arbitrary byte values rather than preserving undef.
- The cache deduplicates by allocation contents ignoring alignment, then separately tries to raise global alignment; this needs care for differing alignment users.

## Test/Build Signals

- Static tests should include immutable and mutable statics, TLS, `#[used]`, `#[link_section]`, local and upstream statics, and imported extern statics.
- Constant allocation tests should include relocations, trailing bytes, pointer offsets, vtable pointers, function pointers, and zero-sized allocations.
- Alignment tests should vary type alignment and target `min_global_align`.
- Linkage tests should cover `extern_weak`, external imported declarations, and local hidden statics.
- Darwin TLS and wasm custom section tests currently identify unimplemented areas.
