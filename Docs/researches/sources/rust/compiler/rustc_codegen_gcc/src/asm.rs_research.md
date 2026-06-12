# Research: sources/rust/compiler/rustc_codegen_gcc/src/asm.rs

## Purpose

`asm.rs` lowers Rust inline and global assembly into libgccjit/GCC extended asm. It bridges semantic differences between Rust asm operands and GCC operand lists, explicit registers, clobbers, asm-goto labels, syntax modes, and template modifiers.

## Important APIs and Data Structures

- `AsmBuilderMethods for Builder` implements `codegen_inline_asm()`.
- `AsmCodegenMethods for CodegenCx` implements `codegen_global_asm()` and `mangled_name()`.
- `AsmOutOperand` and `AsmInOperand` buffer reordered GCC operands while preserving Rust operand indices.
- `ConstraintOrRegister` distinguishes register-class constraints from explicit register names.
- Helper functions include `reg_to_gcc`, `explicit_reg_to_gcc`, `reg_class_to_gcc`, `dummy_output_type`, `estimate_template_length`, and `modifier_to_gcc`.

## Control Flow

Inline asm lowering rejects unwinding asm, determines architecture and syntax, scans operands to avoid illegal clobbers, emits normal temporary output variables first, emits explicit register variables second, then builds the escaped template string with remapped operand indices. It creates an extended asm or asm-goto block, attaches output/input operands and clobbers, applies flags/memory/volatile behavior from options, emits unreachable for noreturn non-goto asm, and stores temporary outputs back into Rust places.

Global asm lowering builds a top-level asm string, strips `//` comments from string pieces, injects const/symbol operands, preserves referenced functions as used, wraps output in `.text` section directives, checks for nul bytes, and sends it to libgccjit.

## Dependencies

The file depends on rustc asm AST/target metadata, SSA asm traits, MIR operands and places, `gccjit`, backend `Builder`/`CodegenCx`, callee/static lookup, and backend diagnostics for nul bytes or unwinding asm.

## Integration Points

Rust `asm!`, `global_asm!`, and asm-goto constructs are routed through these trait implementations during MIR/codegen lowering. The build-system `asm_tests` runner invokes rustc's assembly test suite with this backend.

## Risks

Operand index remapping is subtle because GCC groups outputs before inputs and has separate clobbers. Explicit register variables must be emitted immediately before asm; extra instructions can break GCC semantics. Architecture constraint and modifier tables are large and easy to get wrong. Nul bytes are rejected because GCC's APIs use C strings. Some explicit register classes are marked unreachable or unimplemented.

## Test and Build Signals

Signals include successful rustc assembly tests, correct inline asm behavior in run-pass cases, no diagnostics for valid asm, proper errors for unwinding or nul-byte asm, and target-specific coverage for register constraints and modifiers.
