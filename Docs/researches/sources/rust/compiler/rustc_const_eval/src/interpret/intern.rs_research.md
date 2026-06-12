# Research: sources/rust/compiler/rustc_const_eval/src/interpret/intern.rs

## Purpose

This file moves allocations produced during compile-time evaluation from transient interpreter memory into rustc's global allocation store. It recursively interns allocations reachable from a constant result, assigns final mutability, handles nested statics for static initializers, and rejects allocation/provenance states that cannot be represented safely in global memory.

## Important APIs/data structures

- `CompileTimeMachine` is a trait alias for CTFE-style machines using `CtfeProvenance`, compile-time memory kinds, and the expected allocation map.
- `HasStaticRootDefId` exposes the static currently being evaluated so nested allocations can be represented as nested statics.
- `InternKind::{Static, Constant, Promoted}` drives mutability and root-allocation behavior.
- `InternError::{BadMutablePointer,DanglingPointer,ConstAllocNotGlobal,PartialPointer}` reports interning-specific failures.
- `prepare_alloc` validates allocation kind, merges byte-level provenance, and finalizes allocation mutability.
- `intern_shallow` removes one local allocation, prepares it, stores it in `tcx`, and returns its referenced provenances.
- `intern_as_new_static` creates synthetic nested static query data for allocations nested under a static.
- `intern_const_alloc_recursive` performs graph traversal from the returned allocation.
- `intern_const_alloc_for_constprop` and `InterpCx<DummyMachine>::intern_with_temp_alloc` provide narrower interning paths for const propagation and temporary allocation construction.

## Control flow

Recursive interning first derives root and inner mutability from `InternKind`. Constants and promoteds intern all new allocations immutable. Immutable statics keep the root mutable only when the root type is not `Freeze`, while inner allocations are immutable. Mutable statics intern both root and inner allocations mutable.

The root allocation is handled specially: static roots are prepared but not removed because the caller still needs them for the static initializer result, while constants/promoteds are interned immediately through `intern_shallow`. A worklist of provenances is then processed. Each pointer is checked for mutability constraints before existing global allocations are skipped. New local allocations are interned with inner mutability, added to a `just_interned` set, and their outgoing provenances are appended. Mutable pointers into newly interned immutable allocations are delayed so dangling errors can take precedence; outside unleash-Miri mode, accepting such a pointer after validation is treated as a compiler bug.

## Dependencies

- rustc HIR definition feeding APIs for synthetic nested statics.
- `rustc_middle::mir::interpret` allocation, provenance, and const allocation types.
- CTFE memory kinds from `crate::const_eval`.
- Interpreter memory allocation map and allocation representation.
- Session diagnostics for delayed bugs and nested-static-in-thread-local errors.

## Integration points

- CTFE callers use `intern_const_alloc_recursive` after evaluating constants, promoteds, and statics.
- Static evaluation integrates through `HasStaticRootDefId` and `intern_as_new_static`, which feeds nested static queries and links `AllocId` to a generated `DefId`.
- Const propagation uses `intern_const_alloc_for_constprop` when it expects no nested provenance.
- `intern_with_temp_alloc` lets the `DummyMachine` create a temporary allocation, mutate it through a callback, and intern it read-only for global reuse.
- Validation is intentionally separate: this code gathers broad pointer coverage, while validation provides better user-facing locations.

## Risks

- Mutability policy is soundness-critical: immutable interning with surviving mutable pointers would let shared constants mutate global memory.
- Per-byte or partial pointer provenance cannot be represented by backends and must be rejected.
- `const_allocate`d heap allocations must have been made global before interning; otherwise the resulting const value would contain unsupported heap state.
- The root static self-reference exception is narrow and relies on later validation for legality.
- `intern_shallow` temporarily removes allocations and must restore them on preparation failure to keep memory consistent.
- `swap_remove` ordering is explicitly marked with a FIXME, so callers should not rely on allocation-map order here.

## Test/build signals

- Tests should cover constants/promoteds with nested references, immutable statics with interior mutability, `static mut` initializers containing inner references, recursive statics, dangling pointers, raw pointers in unions, and `const_allocate`/`const_make_global` behavior.
- Thread-local statics with nested allocations should trigger the dedicated diagnostic path.
- Const-prop paths should assert or panic if nested provenance unexpectedly appears.
- Build sensitivity is high around HIR feed APIs, allocation/provenance APIs, and CTFE memory-kind definitions.
