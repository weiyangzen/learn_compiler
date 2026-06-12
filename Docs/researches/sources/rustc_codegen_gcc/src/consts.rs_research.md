# Research: sources/rustc_codegen_gcc/src/consts.rs

## Purpose

`consts.rs` lowers Rust constant allocations and statics into libgccjit globals, including initializer construction, alignment, TLS, readonly marking, imported statics, and used-symbol handling.

## Important APIs/Data Structures

- `const_alloc_to_gcc()` converts `ConstAllocation` to a GCC rvalue with allocation-content caching.
- `const_alloc_to_gcc_uncached()` builds packed struct constants from raw bytes and relocation pointers.
- `StaticCodegenMethods` implementation provides `static_addr_of()` and `codegen_static()`.
- `CodegenCx::{static_addr_of_mut, get_static, get_static_inner, add_used_global, add_used_function}` manage static/global declarations and references.
- `check_and_apply_linkage()` handles imported linkage and external declarations for statics.

## Control Flow

Constant allocations are normalized for cache lookup by ignoring alignment, then converted if not already cached. The uncached path walks provenance relocations, emits byte chunks before each pointer, lowers relocation pointers through `scalar_to_backend()`, and emits a packed struct containing all pieces. `codegen_static()` evaluates the static initializer, gets or declares the target global, applies alignment, sets the initializer, marks immutable statics readonly under the master feature, handles TLS and platform-specific sections where implemented, and records compiler/linker-used globals.

## Dependencies

The file depends on rustc constant evaluation, interpreter allocation/provenance APIs, ABI layout and alignment, codegen attributes, HIR linkage, `CodegenCx`, `base::global_linkage_to_gcc()`, `common.rs` constant helpers, and `type_of::LayoutGccExt`.

## Integration Points

`common.rs` calls `const_alloc_to_gcc()` for memory global allocations and uses `get_static()` for static pointers. `builder.rs` implements `StaticBuilderMethods::get_static()` by forwarding here. `declare.rs` provides the actual GCC global declaration primitives used by this file.

## Risks

`add_used_global()` is a placeholder, so `#[used]` global behavior may be incomplete. Boolean static value widening, Darwin TLS alignment workaround, wasm custom sections, and some link-section handling are unimplemented or FIXME. Imported weak linkage is only partially represented. Cache normalization ignores alignment by design, so alignment must be enforced at global use sites.

## Test/Build Signals

Signals include immutable and mutable statics, nested statics, TLS statics, imported extern statics, weak imports, statics with pointer relocations, vtable/type-id constants, `#[used]`, custom link sections, wasm and Darwin targets, and const allocations with different alignments but identical bytes.
