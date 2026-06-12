# Research: sources/rust/compiler/rustc_codegen_ssa/src/meth.rs

## Purpose

`meth.rs` contains method/vtable helpers for dynamic dispatch codegen. It loads function and metadata entries from vtables, creates or retrieves cached vtable globals, and supports virtual function elimination metadata in fat LTO builds.

## Important APIs and Data Structures

- `VirtualIndex(u64)` represents an entry index in a vtable.
- `VirtualIndex::from_index` constructs an index from a `usize`.
- `VirtualIndex::get_optional_fn` loads a possibly-null function pointer entry.
- `VirtualIndex::get_fn` loads a non-null function pointer entry and attaches non-null metadata where applicable.
- `VirtualIndex::get_usize` loads a `usize` metadata entry such as size or alignment.
- `dyn_trait_in_self` extracts the principal dyn trait ref from a valid self receiver type.
- `get_vtable` retrieves or creates the global vtable for a concrete type and optional erased trait ref.
- `load_vtable` is the shared vtable entry load helper.

## Control Flow

`VirtualIndex` methods compute a byte offset by multiplying the index by target pointer size, choose the expected backend type, and delegate to `load_vtable`. `get_vtable` first checks the codegen context's vtable cache. On a miss, it asks `TyCtxt` for the vtable allocation, takes a static address, applies virtual-call visibility metadata, creates vtable debuginfo, caches the value, and returns it.

`load_vtable` uses a special type-checked load path when virtual function elimination is enabled and fat LTO is active. In that mode it extracts a principal trait from the receiver type, computes a type id for the trait ref, and emits a backend type-checked load. Otherwise it computes an inbounds pointer offset, loads with pointer alignment, marks the load invariant, and optionally attaches non-null metadata.

## Dependencies

The file depends on `rustc_middle::ty` for type and trait-ref inspection, `rustc_target::callconv::FnAbi` for function pointer backend types, `rustc_symbol_mangling::typeid_for_trait_ref` for virtual function elimination, `rustc_session::config::Lto`, and crate-local backend traits.

## Integration Points

`base.rs` uses `meth::get_vtable` during unsizing to trait objects and uses `load_vtable` during trait upcasting. MIR call lowering uses `VirtualIndex` to resolve dynamic dispatch targets. Backend implementations provide the cache, static allocation addressing, vcall visibility metadata, debuginfo creation, type-checked loads, invariant load marking, and metadata attachment.

## Risks

Vtable layout offsets must match `TyCtxt` vtable allocation layout exactly. `dyn_trait_in_self` walks receiver types and has a FIXME for arbitrary self types with unrelated dyn trait arguments, so new receiver forms can expose incorrect principal trait extraction. The virtual-function-elimination path only applies under fat LTO and requires a principal trait; incorrect non-null assumptions or type ids could miscompile dynamic dispatch.

## Test and Build Signals

Signals include dynamic dispatch codegen tests, trait-object upcasting tests, vtable debuginfo tests, fat LTO builds with virtual function elimination, and tests around arbitrary self types. Runtime failures would commonly appear as wrong virtual calls, null function pointer behavior changes, or backend verifier complaints about vtable load metadata.
