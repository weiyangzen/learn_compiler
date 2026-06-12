# Research: sources/rust/compiler/rustc_ast_lowering/src/asm.rs

## Purpose
This file lowers AST inline assembly (`asm!`) into HIR inline assembly while validating target support, feature gates, register/register-class names, ABI clobbers, template modifiers, register conflicts, and asm-goto output restrictions.

## Important APIs/Data Structures
- `LoweringContext::lower_inline_asm` is the only public lowering entry in this file.
- AST inputs include `InlineAsm`, `InlineAsmOperand`, `InlineAsmRegOrRegClass`, `InlineAsmTemplatePiece`, and `InlineAsmOptions`.
- HIR outputs include `hir::InlineAsm` and `hir::InlineAsmOperand`.
- Validation uses `rustc_target::asm` architecture, register, register-class, and clobber ABI APIs.
- Diagnostics come from `super::errors` and feature-gate helpers.

## Control Flow
The function first determines the active asm architecture, with a rustdoc escape hatch for foreign architectures. It emits architecture and option feature errors, parses and deduplicates `clobber_abi` entries, then lowers each operand into HIR. Register operands parse through target-specific register/class parsers, symbol operands become either `SymStatic` paths or function expressions, const operands lower const blocks, and label operands lower blocks. After operand lowering, the function validates template modifiers against operand kind and register class, checks clobber-only classes, detects explicit register overlap conflicts, injects ABI clobber outputs when needed, feature-gates asm labels with outputs, and finally arena-allocates the lowered template, operands, strings, and line spans.

## Dependencies
The module depends on AST/HIR inline asm types, `rustc_target::asm`, feature-gate diagnostics from `rustc_session`, `rustc_errors`, target/session state through `LoweringContext`, and `FxHashMap`/`FxHashSet`/`FxIndexMap` for validation state.

## Integration Points
Expression lowering calls this when it encounters AST inline assembly. Target configuration and feature flags influence which constructs are accepted. HIR consumers later type-check operands, validate semantics further, and feed backend codegen.

## Risks
Register overlap and clobber logic is architecture-sensitive; incorrect validation can either reject valid asm or allow unsound register conflicts. Rustdoc's foreign-architecture path intentionally produces placeholder error registers and must not run target-specific unwraps without an architecture. Feature gates must stay synchronized with language stability policy and compiletest capabilities.

## Test/Build Signals
Inline assembly UI tests, target-specific compiletests, feature-gate tests, and rustdoc asm tests are the main coverage. A full compiler build catches type/API drift in `rustc_target::asm` and HIR operand definitions.
