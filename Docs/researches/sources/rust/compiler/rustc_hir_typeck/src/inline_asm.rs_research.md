# Research: sources/rust/compiler/rustc_hir_typeck/src/inline_asm.rs

## Purpose

`inline_asm.rs` performs type-dependent validation for `asm!` and global assembly operands after expression types are available. It maps Rust operand types to target inline-assembly types, checks register/register-class compatibility, validates target-feature requirements, and emits diagnostics for invalid operand kinds.

## Important APIs and Data Structures

- `InlineAsmCtxt` stores the active target feature set and the current `FnCtxt`.
- `InlineAsmCtxt::new()` builds the context for a body owner from `asm_target_features`.
- `expr_ty()` reads adjusted operand types, resolves inference variables with obligations, and erases regions.
- `get_asm_ty()` maps Rust scalar, pointer, function pointer, `MaybeUninit<T>`, and `repr(simd)` ADT shapes to `InlineAsmType`.
- `check_asm_operand_type()` validates one operand against its register class and emits type, feature, copyability, tied inout, and sub-register formatting diagnostics.
- `check_asm()` iterates all HIR inline-asm operands and dispatches per operand kind.
- `NonAsmTypeReason` records why a type cannot become an asm operand type.

## Control Flow

`check_asm()` first verifies the target has an asm architecture. For each operand, it validates explicit registers, then checks whether a non-clobber register class has at least one supported type under the enabled target features. Operand kinds are then dispatched: `In`, `Out`, `InOut`, and `SplitInOut` use `check_asm_operand_type()`, `Const` requires an integral type, `SymFn` requires a function definition, `SymStatic` relies on lowering guarantees, and labels need no type check.

`check_asm_operand_type()` computes the operand type, tolerates never input operands and already-tainted types, unwraps `MaybeUninit<T>`, and maps the result to an `InlineAsmType`. It then requires `Copy`, enforces tied input/output asm-type equality, checks supported register-class types and required target features, and emits `ASM_SUB_REGISTER` lint suggestions when a placeholder lacks a useful modifier.

## Dependencies

This file depends on `rustc_target::asm` register and type metadata, target architecture/session state, `FnCtxt` inference and trait helpers, `rustc_middle::ty` layout/type queries, HIR inline assembly structures, lint emission, language items such as `MaybeUninit`, and crate-local `RegisterTypeUnstable` diagnostics.

## Integration Points

`FnCtxt` calls this context through its deferred asm checking path after ordinary expression type checking and inference fallback. `lib.rs` calls `fcx.check_asms()` near the end of `typeck_with_inspect()`, so asm validation can use resolved operand types but still report diagnostics before writeback. Register class support comes from target definitions rather than local hard-coded architecture tables.

## Risks

Target and feature handling is sensitive: a register may be syntactically valid but unusable with the current relocation model, target, or features. SIMD handling must evaluate vector lengths and reject empty or invalid element types without ICEing on malformed `repr(simd)` shapes. Tied operands use `InlineAsmType`, so pointer and integer equivalence is intentional but must not hide real register-class mismatches. Suggestions for sub-register modifiers depend on template placeholder indexing and must not be duplicated for tied outputs.

## Test and Build Signals

Signals include UI tests for invalid asm operand types, unsupported register classes, disabled target features, experimental registers, invalid const and sym operands, tied inout mismatches, `MaybeUninit`, SIMD vectors, unsized raw pointers, and `ASM_SUB_REGISTER` lints. Cross-target build/test coverage is important because the type tables and register validation are target-specific.
