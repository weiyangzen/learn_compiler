# Research: sources/rust/compiler/rustc_lint/src/types/improper_ctypes.rs

## Purpose

This file implements FFI-safety lints for types used in foreign declarations, Rust-defined extern functions, external ABI function pointers, and selected `repr(C)` aggregate definitions. It also implements the AIX-specific `uses_power_alignment` lint for `repr(C)` structs whose layout differs from that platform's C ABI alignment rule.

## Important APIs and Data Structures

- Lints: `IMPROPER_CTYPES`, `IMPROPER_CTYPES_DEFINITIONS`, and `USES_POWER_ALIGNMENT`.
- `ImproperCTypesLint`: late lint pass exported by `types.rs`.
- `CItemKind`: distinguishes extern declarations from Rust definitions.
- `FnPos`: distinguishes function argument and return positions.
- `FfiResult`: tri-state result (`FfiSafe`, `FfiPhantom`, `FfiUnsafe`) with unsafe reason/help payloads.
- `IndirectionKind`: classifies `Box`, references, and raw pointers for pointee checks.
- `RootUseFlags`, `OuterTyKind`, `VisitorState`: compact state machine describing root context and immediate containing type.
- `ImproperCTypesVisitor`: recursive type visitor with a cache to prevent infinite recursion.

## Control Flow

The late pass has four main entry paths. `check_foreign_item` checks extern block functions and statics when the ABI is non-Rust, while Rust ABI foreign functions are still scanned for nested external ABI fn pointers. `check_fn` checks Rust-defined extern functions or scans ordinary Rust functions for nested external ABI fn pointers. `check_item` scans statics, consts, aliases, and aggregate definitions; `check_field_def` scans fields for external ABI fn pointers.

`check_foreign_fn` obtains the erased function signature, creates an `ImproperCTypesVisitor` per argument/return type, chooses `VisitorState::fn_entry_point`, and emits declaration or definition lints through `process_ffi_result`. `check_type_for_external_abi_fnptr` uses both HIR and type visitors to pair external ABI fn pointer types with source spans, then checks each function pointer type as an isolated FFI boundary.

`ImproperCTypesVisitor::check_type` normalizes types, rejects hidden opaque types first, and delegates to `visit_type`. `visit_type` recursively handles ADTs, pattern types, primitives, slices, trait objects, strings, tuples, raw pointers/references, arrays, function pointers, foreign types, never, aliases, type parameters, and unexpected internal kinds. ADTs flow to `visit_struct_or_union` or `visit_enum`; fields flow through `visit_variant_fields`.

The visitor treats pointer indirection differently by context: sized pointees behind refs/raw pointers are allowed in Rust-defined extern functions and external ABI fn pointers as opaque caller/callee boundary types, but foreign declarations recurse into pointee safety. `Box` has special compatibility logic and comments marking known behavior debt.

AIX power alignment checking is separate: `check_reprc_adt` calls `check_struct_for_power_alignment`, which inspects fields after the first and recursively checks whether a field's first nested field is a large floating-point value that C would align differently.

## Dependencies

The file depends on `rustc_middle::ty` type structure, HIR visitors, `bitflags`, `FxHashSet`, target OS metadata, ABI classification, diagnostic item names for `CStr`/`CString`, and `repr_nullable_ptr` plus `transparent_newtype_field` from `types.rs`. Diagnostics are emitted through `crate::lints::{ImproperCTypes, UsesPowerAlignment}`.

## Integration Points

`ImproperCTypesLint` is re-exported from `types.rs` and registered as a late lint pass. It integrates with rustc HIR traversal at foreign items, items, fields, and functions. `repr_nullable_ptr` permits selected Option-like enums, including function pointers and non-null pointer wrappers, to pass FFI checks. The pass also coordinates with lint definitions in `rustc_lint_defs` through generated diagnostic payloads in `crate::lints`.

## Risks

The FFI state machine encodes subtle compatibility policy, especially declaration versus definition differences and pointer-to-opaque behavior. Comments identify known questionable `Box` behavior and possible future changes around pointee safety. Recursive types are guarded by a type cache but still mention lack of a recursion limit for irregular recursive types. Layout and non-exhaustiveness checks rely on best-effort assumptions. Span pairing for fn pointers depends on HIR and type visitor ordering matching. AIX alignment detection is target-specific and only meaningful when `tcx.sess.target.os == Os::Aix`.

## Test/Build Signals

Expected tests cover extern block declarations, Rust-defined extern functions, nested external ABI fn pointers, statics, repr(C)/repr(transparent) structs/unions/enums, non-exhaustive variants, `PhantomData`, nullable pointer optimization, arrays by value, unit returns, `CStr`/`CString`, type parameters in extern functions, opaque types, and AIX `uses_power_alignment`. Build sensitivity is high around `TyKind`, HIR visitor APIs, ABI APIs, diagnostic symbols, and `bitflags` definitions.
