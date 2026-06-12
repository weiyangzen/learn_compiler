# Research: sources/rust/compiler/rustc_codegen_llvm/src/asm.rs

## Purpose

`asm.rs` lowers Rust inline assembly and global assembly into LLVM inline asm calls or module-level inline assembly. It translates Rust's target-independent inline assembly operand model into LLVM constraint strings, template placeholders, call attributes, register names, output types, and architecture-specific value conversions.

## Important APIs and Data Structures

- `AsmBuilderMethods::codegen_inline_asm` is the main lowering entry point for MIR inline assembly.
- `AsmCodegenMethods::codegen_global_asm` emits crate/module-level assembly through `llvm::append_module_inline_asm`.
- `AsmCodegenMethods::mangled_name` asks LLVM for the final mangled symbol name for a function instance.
- `inline_asm_call` builds the LLVM function type, verifies the constraint string, creates the LLVM inline asm value, emits `call`, `invoke`, or `callbr`, and attaches `srcloc` metadata.
- Register helpers include `reg_to_llvm`, `modifier_to_llvm`, `dummy_output_type`, and per-architecture index helpers for x86, AArch64, and Hexagon registers.
- Type/value fixup helpers include `llvm_asm_scalar_type`, `llvm_fixup_input`, `llvm_fixup_output`, and `llvm_fixup_output_type`.

## Control Flow

Inline assembly lowering first scans operands to collect output constraints and output LLVM types, handling discarded outputs, clobber-only classes, late outputs, tied `inout` operands, and special x87/mmx stack clobbers. It then scans inputs, converts Rust values into LLVM-compatible forms, adds register or symbol constraints, and records operand-to-constraint indices.

The template is rebuilt by escaping literal `$`, replacing placeholders with LLVM operand references, injecting constants directly, formatting symbol operands with the `c` modifier, and appending label operands for asm-goto. After explicit clobbers, the lowering adds implicit flag and memory clobbers based on `InlineAsmOptions`, chooses volatility, stack alignment, output aggregate type, and AT&T or Intel dialect. The resulting LLVM inline asm call is emitted through `inline_asm_call`, then memory-effect and `willreturn` attributes are applied from `PURE`, `NOMEM`, and `READONLY`.

For outputs, the code visits the normal destination and asm-goto labels, extracts each result from a scalar or struct result, applies output fixups, and stores it back through `OperandValue::Immediate`. Global assembly follows a simpler path: choose x86 syntax prefix, splice constants or escaped symbol names into the template, mark referenced globals as compiler-used, and append the text to the LLVM module.

## Dependencies

This file depends on Rust inline assembly definitions from `rustc_target::asm`, operand/layout information from `rustc_codegen_ssa` and `rustc_middle`, the LLVM builder/context wrappers in `builder`, `context`, `common`, and `type_of`, and LLVM FFI calls such as `LLVMRustInlineAsmVerify`, `LLVMGetInlineAsm`, `LLVMRustGetMangledName`, and metadata APIs. It also relies on `attributes` for call-site attributes and target feature information from `TyCtxt`.

## Integration Points

`asm.rs` implements the LLVM backend portions of the `AsmBuilderMethods` and `AsmCodegenMethods` traits used by the generic SSA codegen layer. Diagnostics from LLVM inline assembly are later mapped back to source locations by `back/write.rs` using the `srcloc` metadata attached here. Global asm symbol references integrate with compiler-used tracking to keep referenced functions and statics alive through optimization.

## Risks

The largest risk is architecture-specific drift between Rust's inline asm register model and LLVM's constraint/modifier expectations. Mistakes in `reg_to_llvm`, `modifier_to_llvm`, clobber sets, or dummy output types can produce invalid constraints or wrong register allocation. The fixup routines encode many LLVM ABI quirks for half floats, pointer-sized scalars, vector lanes, NaN boxing, and register-width arithmetic; regressions can silently miscompile asm operands. `callbr`/`invoke` selection and output storage across labels must remain consistent with `NORETURN`, `MAY_UNWIND`, and asm-goto semantics.

## Test and Build Signals

Useful signals include successful `rustc_codegen_llvm` builds, compile tests for inline asm across supported architectures, tests that validate LLVM constraint generation, asm-goto tests with outputs and labels, x86 Intel/AT&T syntax tests, global asm symbol retention tests, and diagnostics that point at the correct assembly line through `srcloc`. Cross-target build coverage is especially important because many branches are architecture-specific.
