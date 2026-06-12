# Research: sources/rust/compiler/rustc_codegen_ssa/src/traits/asm.rs

## Purpose
This file defines shared representations and backend hooks for inline and global assembly codegen.

## Important APIs/data structures
`InlineAsmOperandRef` represents `In`, `Out`, `InOut`, `Const`, `SymFn`, `SymStatic`, and `Label` operands with backend values, places, registers, instances, and basic blocks. `GlobalAsmOperandRef` covers constant and symbol operands for global assembly. `AsmBuilderMethods::codegen_inline_asm` and `AsmCodegenMethods::codegen_global_asm`/`mangled_name` are the main traits.

## Control flow
Shared MIR codegen prepares typed operand references and calls backend inline-asm emission with template pieces, options, source line spans, destination block, and unwind/catch funclet data. Global assembly goes through a codegen context hook with template and operands. Name mangling is delegated to the backend.

## Dependencies
Dependencies include AST inline assembly template/options, HIR `DefId`, `Instance`, spans, target register/register-class metadata, `OperandRef`, `PlaceRef`, and `BackendTypes`.

## Integration points
`BuilderMethods` inherits `AsmBuilderMethods`, so MIR terminator/statement lowering can emit inline assembly. `mono_item.rs` and global asm codegen paths ultimately rely on `AsmCodegenMethods` for global assembly blocks.

## Risks
Operand shape must match constraints, late-output semantics, and destination/unwind control-flow edges. Incorrect mangling breaks symbol references. Backend differences in assembly dialect and target features require careful implementation outside this trait.

## Test/build signals
Signals include `asm!` and `global_asm!` UI/codegen tests, register constraint tests, label operand tests, unwind/catch assembly tests, and backend-specific mnemonic support tests.
