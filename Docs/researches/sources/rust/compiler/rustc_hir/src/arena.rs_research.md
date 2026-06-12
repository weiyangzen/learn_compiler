# Research: sources/rust/compiler/rustc_hir/src/arena.rs

## Purpose
This file declares the HIR-specific types that must be allocated by rustc's arena infrastructure. It exports a higher-order macro that another macro consumes to generate arena allocation support.

## Important APIs and Data Structures
`arena_types!($macro:path)` invokes the supplied macro with a list containing `asm_template: rustc_ast::InlineAsmTemplatePiece`, `attribute: rustc_hir::Attribute`, `owner_info: rustc_hir::OwnerInfo<'tcx>`, and `macro_def: rustc_ast::MacroDef`. The comment notes that `Copy` types are already allocatable and do not need entries.

## Control Flow
There is no runtime control flow. At macro-expansion time, the caller passes a macro path and receives the list of HIR arena allocation types in the format expected by rustc's arena generation machinery.

## Dependencies
The macro references `rustc_ast` and `rustc_hir` type paths and assumes a `'tcx` lifetime parameter in the consuming macro context. It is exported with `#[macro_export]`.

## Integration Points
`rustc_arena` or crate-level arena definitions consume `arena_types!` to generate the `Arena` allocation API for HIR. This file is a compact registration point between HIR data definitions and compiler arena allocation.

## Risks
Forgetting to add a non-`Copy` HIR type that needs arena allocation can force ad hoc allocation elsewhere or cause missing-method compile errors. Incorrect paths or lifetime assumptions break macro expansion. Removing entries affects allocation APIs used across HIR lowering and later compiler passes.

## Test/Build Signals
The strongest signal is successful compilation of `rustc_hir` and any generated arena APIs. HIR lowering tests and compiler bootstrap catch missing arena allocation support for newly introduced HIR-owned types.
