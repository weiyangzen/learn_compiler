# Research: sources/rust/compiler/rustc_codegen_ssa/src/mono_item.rs

## Purpose
This file extends monomorphized items with codegen-unit predefinition and definition behavior. It routes functions, statics, global assembly, and naked functions to the correct codegen path.

## Important APIs/data structures
`MonoItemExt<'a, 'tcx>` defines `define`, `predefine`, and `to_raw_string`. The implementation for `MonoItem<'tcx>` matches `MonoItem::Static`, `MonoItem::GlobalAsm`, and `MonoItem::Fn`. It uses `MonoItemData`, `Linkage`, `Visibility`, `CodegenFnAttrFlags::NAKED`, and backend `BuilderMethods`.

## Control flow
`predefine` computes the symbol name and declares statics or non-naked functions through backend predefinition hooks. Naked functions are skipped during predefinition because they become global assembly. `define` emits statics, global assembly, normal functions via `base::codegen_instance`, and naked functions via `naked_asm::codegen_naked_asm`. Debug tracing brackets both phases.

## Dependencies
Dependencies include `rustc_middle::mono`, HIR linkage attributes, codegen function attributes, `base`, `mir::naked_asm`, and the codegen traits re-exported from `traits`.

## Integration points
This file is used by codegen-unit compilation when turning mono items into backend declarations and definitions. It connects monomorphization metadata to backend declaration traits, static codegen, function codegen, and global assembly emission.

## Risks
Naked functions must not be predeclared/defined as normal functions or ABI/codegen behavior changes. Symbol names must match the mono item identity and linkage/visibility. `to_raw_string` includes argument pointer addresses for diagnostic uniqueness, so it is not a stable semantic identifier.

## Test/build signals
Relevant signals are codegen-unit tests for statics/functions/global asm, naked assembly tests, symbol visibility/linkage tests, and tracing or incremental build diagnostics around monomorphized item emission.
