# Research: sources/rust/compiler/rustc_codegen_ssa/src/mir/naked_asm.rs

## Purpose

`naked_asm.rs` lowers `#[naked]` functions by transforming their single MIR inline-assembly terminator into backend global assembly. It wraps the user template with target-specific symbol, section, visibility, alignment, and function-signature directives.

## Important APIs and data structures

- `codegen_naked_asm` is the public entry point for naked function emission.
- `inline_to_global_operand` converts allowed MIR inline asm operands into `GlobalAsmOperandRef`.
- `prefix_and_suffix` constructs assembly text around the user template for each binary format.
- `wasm_functype`, `wasm_type`, and `wasm_primitive` build WebAssembly `.functype` signatures from `FnAbi`.

## Control flow

`codegen_naked_asm` fetches the instance MIR and asserts that the start block terminates with inline asm. It converts operands to global-asm operands, gets the mangled symbol name and function ABI, builds the format-specific prefix/suffix, concatenates prefix, user template, and suffix, then calls `cx.codegen_global_asm`.

`inline_to_global_operand` only accepts const operands, function symbols, and static symbols. Constants are monomorphized and evaluated before conversion to assembly strings. Function symbols are resolved to concrete instances. Register inputs/outputs and labels are rejected because naked asm is emitted as global asm rather than normal inline asm.

`prefix_and_suffix` branches on target binary format. ELF, Mach-O, COFF, Wasm, and XCOFF each get appropriate section/linkage/visibility/alignment directives, symbol labels, and end markers. ARM/Thumb instruction set directives are inserted where needed. Wasm additionally emits `.functype` based on the ABI and pointer size.

## Dependencies

The file depends on target specification data (`Arch`, `BinaryFormat`, `Env`, `Os`), HIR linkage and instruction-set attributes, MIR inline asm operands, mono item visibility/linkage, type layout and function ABI traits, `common::asm_const_to_str`, and `AsmCodegenMethods`.

## Integration points

- Used by the broader codegen path for functions marked with the naked attribute.
- Consumes MIR generated for naked functions, which must have an inline asm terminator in the start block.
- Emits through the same global asm backend path used by other assembly emission.
- Shares inline asm constant and symbol conversion concepts with `block.rs`, but restricts operands to those valid in global assembly.

## Risks

- Assembly directives are highly target-format-specific; mistakes can cause assembler failures or incorrect symbol linkage.
- Some linkage forms are rejected with fatal diagnostics because they are incompatible with naked global asm.
- XCOFF support is necessarily incomplete because the LLVM parser lacks many directives.
- Wasm signature generation must stay aligned with ABI lowering, especially hidden indirect returns, scalar pairs, casts, and pointer width.
- Naked asm has no normal function prologue/epilogue safety net, so operand restrictions are important.

## Test/build signals

Signals include target-specific codegen/assembly tests for naked functions on ELF, Mach-O, COFF, Wasm, ARM/Thumb, and any supported XCOFF scenarios. Assembler acceptance, symbol visibility/linkage checks, and wasm `.functype` validation are key build signals.
