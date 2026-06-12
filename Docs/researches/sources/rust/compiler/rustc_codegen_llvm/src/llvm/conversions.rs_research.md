# Research: sources/rust/compiler/rustc_codegen_llvm/src/llvm/conversions.rs

## Purpose

This file defines small conversion traits and implementations that translate backend-independent rustc data types into LLVM-specific FFI enums, and translate selected LLVM enum values back into backend-independent representations. It keeps low-level FFI call sites from duplicating match statements for visibility, predicates, atomics, debug-info emission, and type-kind classification.

## Important APIs and Data Structures

- `FromGeneric<T>` converts a rustc/generic enum value into an LLVM wrapper enum.
- `ToGeneric<T>` converts an LLVM wrapper enum value back into a generic rustc representation.
- Implemented `FromGeneric` mappings:
  - `SymbolVisibility` to `llvm::Visibility`
  - `IntPredicate` to `llvm::IntPredicate`
  - `RealPredicate` to `llvm::RealPredicate`
  - `AtomicRmwBinOp` to `llvm::AtomicRmwBinOp`
  - `AtomicOrdering` to `llvm::AtomicOrdering`
  - `DebugInfo` to `llvm::debuginfo::DebugEmissionKind`
- Implemented `ToGeneric` mapping:
  - `llvm::TypeKind` to `rustc_codegen_ssa::common::TypeKind`

## Control Flow

There is no runtime control flow beyond direct enum matching. Each conversion is total for the currently known variants of the source enum. The debug-info conversion deliberately maps both `DebugInfo::Limited` and `DebugInfo::Full` to LLVM `FullDebug`, while `LineTablesOnly` is kept separate.

The type-kind conversion covers LLVM scalar, aggregate, pointer, vector, metadata/token, scalable vector, bfloat, and AMX type kinds.

## Dependencies

This file depends on:

- `rustc_codegen_ssa::common` for backend-independent predicates, atomic RMW operations, and type kinds.
- `rustc_middle::ty::AtomicOrdering`.
- `rustc_session::config::DebugInfo`.
- `rustc_target::spec::SymbolVisibility`.
- `crate::llvm` for LLVM wrapper enums exposed by the local FFI layer.

## Integration Points

- Builder, attribute, declaration, and FFI wrapper code can import these traits to convert generic rustc concepts at the boundary where LLVM functions require LLVM enum values.
- The `DebugInfo` conversion directly affects the debuginfo emission mode passed to LLVM.
- The `TypeKind` conversion helps higher-level code reason about LLVM-reported type classes using the backend-independent `TypeKind` enum used across codegen traits.

## Risks

- These mappings must stay exhaustive as rustc or LLVM wrapper enums gain new variants. A new variant generally causes a compile failure, which is preferable to silent mis-mapping.
- `SymbolVisibility::Interposable` maps to LLVM default visibility; this is intentional but may be easy to misread as preserving a distinct interposable state.
- Debug-info mode mapping is policy-laden: `Limited` still maps to full LLVM debug emission for compatibility reasons described in the comment. Changing it could affect debugger/tool behavior.
- Atomic ordering and predicate conversions are semantic contracts with LLVM. Incorrect mapping would produce wrong-code risks in comparisons or atomic operations.

## Test and Build Signals

- Ordinary compilation catches missing enum variants.
- Codegen tests for integer/real comparisons, atomic RMW/orderings, symbol visibility, and debug-info modes are the meaningful behavioral signals.
- Debug-info tests should distinguish `none`, line directives, line tables, limited, and full modes.
- This research pass did not run tests; it inspected only the listed source file.
