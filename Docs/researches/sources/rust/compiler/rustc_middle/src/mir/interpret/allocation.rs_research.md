# Research: sources/rust/compiler/rustc_middle/src/mir/interpret/allocation.rs

## Purpose
This file implements the virtual memory allocation representation used by the MIR interpreter, CTFE, and Miri-like execution, including bytes, provenance, initialization state, alignment, mutability, encoding, scalar reads/writes, and copying helpers.

## Important APIs/Data Structures
`AllocBytes` abstracts byte storage. `Allocation<Prov, Extra, Bytes>` stores bytes, `ProvenanceMap`, `InitMask`, alignment, mutability, and machine-specific extra state. `AllocFlags` compresses alignment, mutability, and all-zero encoding state. `ConstAllocation<'tcx>` wraps interned constant allocations. `AllocError` and `AllocResult` model allocation-local errors. `AllocRange` describes memory access ranges, and `AllocInit` selects uninitialized or zeroed allocation initialization.

## Control Flow
Constructors create initialized byte allocations or zeroed buffers with lazy init masks. Encoding special-cases all-zero bytes and stores provenance, init mask, and extra state. `adjust_from_tcx` copies allocation bytes and rewrites CTFE pointer provenance and encoded offsets for another machine provenance type. Read paths check initialization, decode target-endian integers, optionally read pointer provenance, and reject pointer-as-int when provenance cannot be discarded. Write paths mark ranges initialized, clear old provenance, write scalar bytes, and insert pointer provenance. Native write and copy helpers directly manipulate provenance/init masks for performance-sensitive interpreter operations.

## Dependencies
The file depends on `init_mask` and `provenance_map`, ABI layout/alignment, HIR mutability, interpreter scalar/pointer/error types, target-endian integer helpers, rustc serialization, and interning.

## Integration Points
CTFE and interpreter memory modules use `Allocation` as low-level storage. Codegen reads interned allocations and provenance relocations. Miri-like machines can supply alternate provenance and byte storage via generics and `AllocBytes`.

## Risks
The core invariant is that uninitialized bytes have no provenance; write and clear paths must maintain it. Raw byte accessors deliberately bypass safety checks and are only valid for narrow callers. Partial pointer reads and pointer-as-int behavior depend on provenance mode. The source snapshot contains a duplicated `size: Size` parameter in `try_new`, which is a compile-time risk if present in the checked tree.

## Test/Build Signals
Allocation, CTFE, and Miri tests should cover scalar read/write, uninitialized reads, pointer provenance, partial pointer copies, native writes, encoding of zero allocations, interning hash behavior, and copy repetition. The duplicated parameter would be caught by a Rust build before runtime tests.
