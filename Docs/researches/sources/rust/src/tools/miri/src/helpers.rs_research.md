# Research: sources/rust/src/tools/miri/src/helpers.rs

## Purpose

`helpers.rs` collects broadly reused utilities for Miri's interpreter context. It provides rustc item/path resolution, constant and type lookup for libc/Windows symbols, exported-symbol iteration, field projection helpers, allocation/string/pointer utilities, isolation and target-OS checks, freeze-sensitive memory traversal, linker-section lookup, and small conversion helpers. It is the common utility layer used by shims, intrinsic emulation, diagnostics, and machine setup.

## Important APIs/Data Structures

- `try_resolve_path`, `resolve_path`, and `path_ty_layout` resolve Rust items and layouts by crate/module path.
- `iter_exported_symbols` visits local exported/used items plus linked dependency exported symbols.
- `EvalContextExt` adds many methods to `MiriInterpCx`: `eval_path*`, `eval_libc*`, `eval_windows*`, `project_field_named`, `write_int*`, `call_function`, `visit_freeze_sensitive`, pointer/string readers and writers, OS/isolation checks, `lookup_link_section`, and `mangle_internal_symbol`.
- `MiriMachine::current_user_relevant_span`, `caller_span`, and `user_relevance` centralize span selection for diagnostics.
- `bool_to_simd_element`, `windows_check_buffer_size`, `ToUsize`, and `ToU64` are small cross-module helpers.
- `enter_trace_span!` wraps rustc tracing for Miri's machine.

## Control Flow

Path resolution starts from crate names, walks module children by symbol name and namespace, and returns a mono `Instance` or `DefId`. Exported-symbol traversal first handles local HIR definitions with extern/used codegen attributes, then walks dependency-format linked crates and their non-generic exported symbols.

Most interpreter helpers are thin wrappers around rustc interpreter operations: they read operands, derive layouts, project fields, dereference pointers, and write scalars or bytes. More involved flows include `call_function`, which loads MIR, builds a caller-side function ABI, and initializes a stack frame, and `visit_freeze_sensitive`, which recursively walks a memory place without reading its discriminants when that would be unsound, splitting ranges into frozen and `UnsafeCell` regions.

Isolation helpers either abort, warn, or silently reject operations based on `RejectOpWith`. String helpers scan target memory until a terminator, then return or write byte/UTF-16/wchar sequences. `lookup_link_section` scans exported statics, evaluates matching linker sections, and supports function pointers or arrays of function pointers.

## Dependencies

This file depends heavily on rustc internals: `TyCtxt`, HIR definitions, codegen attributes, exported symbols, layouts, `CrateType`, target OS metadata, spans, and symbol mangling. It also uses interpreter primitives such as `MPlaceTy`, `ImmTy`, `Pointer`, `Scalar`, `Projectable`, `ValueVisitor`, allocation ranges, and stack-frame APIs. Runtime support comes from `rand`, `getrandom`, mutex-protected warning deduplication, and Miri modules for diagnostics, machine state, borrow tracking, and shims.

## Integration Points

The helpers are imported through `pub use crate::helpers::{EvalContextExt as _, ToU64 as _, ToUsize as _}` in `lib.rs`, making the extension methods available crate-wide. Shims use target/OS checks, libc and Windows constants, C string readers/writers, random byte generation, and isolation rejection. Machine hooks use span helpers for allocation diagnostics. Intrinsics and SIMD code use `bool_to_simd_element` and pointer/layout helpers. Runtime initialization and linker-section support use the symbol-resolution and exported-symbol utilities.

## Risks

Path lookup is string-based and can panic for required items, so changes in std/libc/internal module paths can break Miri early. The helper intentionally panics on Windows libc access, which requires callers to route Windows code through Windows-specific constants. `visit_freeze_sensitive` avoids reads for soundness but approximates unions and multi-variant layouts, so changes to rustc layout behavior could affect range classification. C string readers repeatedly fetch allocations byte by byte and can be expensive on very long unterminated strings. Isolation warning deduplication is global by operation name, which is deliberate but can hide repeated context.

## Test/Build Signals

Build coverage comes from compiling every shim and intrinsic that imports `EvalContextExt`. Behavioral signals include Miri tests for libc/Windows shims, environment and filesystem isolation, linker-section/global constructor handling, wide string APIs, random generation, and diagnostics that depend on user-relevant spans. Any path-resolution or OS-constant changes should be validated by running Miri's platform-specific test suites for Unix and Windows targets.
