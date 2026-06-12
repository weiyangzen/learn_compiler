# Research: sources/rust/compiler/rustc_codegen_cranelift/src/debuginfo/gcc_except_table.rs

## Purpose
This module writes GCC-style language-specific data area tables (`.gcc_except_table`) used by System V unwinding. It serializes call-site records, action chains, and type-info references using gimli writer primitives.

## Important APIs and Data Structures
- `GccExceptTable` groups `CallSiteTable`, `ActionTable`, and `TypeInfoTable`.
- `CallSite` records a protected range, landing pad offset, and optional action entry.
- `ActionTable` stores `Action`s and returns stable `ActionOffset`s.
- `ActionKind` currently supports catch actions with a `TypeInfoId`.
- `TypeInfoTable` stores encoded type-info addresses.
- `LenWriter` is a fake writer used to compute encoded sizes without producing bytes.

## Control Flow
`GccExceptTable::write` emits LP-start metadata, type-info encoding and offset, call-site table, action table, padding to four-byte alignment, type-info entries, and final alignment. If type-info exists, it calculates padding so the class-info offset points correctly to an aligned table. Call sites and actions compute their encoded sizes using `LenWriter`, then write ULEB/SLEB fields.

## Dependencies
The module depends on gimli DWARF EH pointer constants, `gimli::write::Writer`, and `Address`. It is pure serialization logic and does not depend directly on rustc or Cranelift.

## Integration Points
`debuginfo/unwind.rs` constructs `GccExceptTable` entries from Cranelift finalized call-site exception-handler metadata, writes them with `WriterRelocate`, and installs the result into `.gcc_except_table` data referenced by FDE LSDAs.

## Risks
Exception table encodings are compact and offset-sensitive. Incorrect LEB size prediction, action-relative offsets, or alignment can break unwinding at runtime. Currently only catch actions are represented; cleanup uses call-site action absence.

## Test/Build Signals
Unwinding tests with cleanup and catch landing pads are needed. Runtime unwinder failures, crashes during panic propagation, or malformed LSDA reports from object/unwind tools indicate issues.
