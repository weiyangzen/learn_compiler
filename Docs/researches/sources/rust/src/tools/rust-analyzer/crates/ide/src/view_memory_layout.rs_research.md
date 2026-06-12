# Research: sources/rust/src/tools/rust-analyzer/crates/ide/src/view_memory_layout.rs

## Purpose
This module computes and displays the recursive memory layout of the type at the cursor. It is an IDE/debug action that can inspect locals, fields, constants, statics, ADTs, type aliases, builtin types, and `Self` types.

## Important APIs and Data Structures
`MemoryLayoutNode` records item name, type name, size, alignment, field offset, parent index, and child range metadata. `RecursiveMemoryLayout` owns a flat vector of nodes and implements `Display` as an indented tree. `FieldOrTupleIdx` abstracts named fields and tuple indices. The entry point is `view_memory_layout(db, position) -> Option<RecursiveMemoryLayout>`.

## Control Flow
The function parses the file, finds the best identifier token, resolves it to a `Definition`, converts supported definitions into a HIR `Type`, and queries its layout. It then creates a root node and recursively reads fields/tuple fields. Children are sorted by layout offset, node child ranges are stored as contiguous slices in the flat vector, and nested layouts are recursed into when available. If a child type has no layout, a placeholder node records the error in the item name.

## Dependencies
The module depends on HIR type/layout APIs (`Type`, `Layout`, `HirDisplay`, fields and tuple fields), IDE definition helpers (`get_definition`, `pick_best_token`), `DisplayTarget`, and syntax token kinds. Tests use fixture annotations, `hir::attach_db`, and `expect-test`.

## Integration Points
The output is connected to the IDE action `View Memory Layout`. Type display uses the first crate's `DisplayTarget`, so names are rendered as the user expects for the current crate. Definition resolution shares infrastructure with go-to-definition-like features.

## Risks
Layout computation can fail for generic, unsized, target-dependent, or otherwise unsupported types. Recursive structures could become large; the code does not impose an explicit depth or node limit. The flat node representation relies on children being appended contiguously before deeper recursion, and consumers must respect `children_start == -1` as no children.

## Test/Build Signals
Local tests cover no-result positions, primitive locals, constants, statics, tuples, `repr(C)` structs, default-layout structs, field selection, and type aliases. Expected display strings validate size, alignment, offset ordering, and recursive formatting.
