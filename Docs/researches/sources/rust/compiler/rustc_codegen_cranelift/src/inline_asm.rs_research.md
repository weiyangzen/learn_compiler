# Research: sources/rust/compiler/rustc_codegen_cranelift/src/inline_asm.rs

## Purpose

This file lowers Rust `asm!` invocations by generating out-of-line assembly wrapper functions. It maps MIR inline assembly operands to registers and stack slots, emits target-specific wrapper assembly, appends that assembly to the current function's assembly buffer, and emits a Cranelift call into the wrapper.

## Important APIs/Data Structures

- `CInlineAsmOperand`: backend-ready operand enum for inputs, outputs, inouts, constants, and symbols.
- `codegen_inline_asm_terminator`: MIR terminator entry point that evaluates operands, handles special cases, emits inline asm, and branches or traps.
- `codegen_inline_asm_inner`: builds an `InlineAssemblyGenerator`, appends generated assembly, and emits the wrapper call.
- `InlineAssemblyGenerator`: owns architecture, template, operands, allocated registers, stack slot offsets, and wrapper size.
- Generator methods: `allocate_registers`, `allocate_stack_slots`, `generate_asm_wrapper`, `prologue`, `epilogue`, `epilogue_noreturn`, `save_register`, and `restore_register`.
- `call_inline_asm`: creates the stack slot, declares/imports the wrapper function, stores inputs, calls the wrapper, and loads outputs.
- `asm_clif_type`: maps Rust types, including `MaybeUninit<T>`, to Cranelift types for output reloads.

## Control Flow

`codegen_inline_asm_terminator` first recognizes two special patterns: Windows `int $$0x29` becomes a trap, and an s390x `stfle` feature-detection pattern becomes a jump or trap because general s390x inline asm is not supported. It then converts MIR operands into `CInlineAsmOperand`s. Function `sym` operands either reference the original symbol for custom ABI functions or create a wrapper with a unique name so externally assembled code can reach the target. Label operands are not supported.

`codegen_inline_asm_inner` allocates registers from target register classes, allocates stack slots for clobbers, inputs, and outputs, generates a uniquely named assembly wrapper, appends it to `fx.inline_asm`, builds input/output offset lists, and calls `call_inline_asm`.

The wrapper generation emits object-format directives for ELF, Mach-O, or COFF, switches x86 syntax as needed, emits prologue code, saves needed registers, restores input registers from the stack buffer, emits the user template with register/const/symbol substitutions, stores output registers, restores clobbered registers, and emits a normal or noreturn epilogue. Implemented prologue/epilogue/register-save paths cover x86_64, AArch64, and RISC-V64.

## Dependencies

The file depends on rustc inline assembly AST/HIR/target metadata, Cranelift call conventions and IR types, rustc ABI information, target triple binary format, and local helpers from `base`, `constant`, `toolchain`, and function wrapper/signature utilities exposed by the prelude.

## Integration Points

Function codegen calls this module for MIR inline assembly terminators and for architecture intrinsic emulation that needs real instructions. AOT compilation later assembles `fx.inline_asm` through the global assembly path. JIT mode rejects non-empty inline assembly output after `compile_fn`, making this module effectively AOT-only for real inline assembly.

## Risks

- Register allocation is simple and can panic with `cannot allocate registers` when classes cannot be satisfied.
- Only selected architectures have prologue, epilogue, save, and restore implementations.
- Wrapper calls use `CallConv::SystemV` and a stack-buffer ABI; mismatches with target conventions could break non-SystemV targets.
- `NORETURN` wrappers end with trap-like instructions but still need correct codegen around destinations.
- The file does not emit unwind info for inline assembly wrappers.
- Symbol operands depend on feature gating and wrapper generation to avoid private-CGU reachability problems.

## Test/Build Signals

Signals include AOT tests for input, output, inout, const, and symbol operands; register class allocation; x86 AT&T and Intel syntax; AArch64 target-feature directives; RISC-V64 wrappers; noreturn asm; SIMD register save/restore; and code paths that use inline asm for LLVM intrinsic emulation. Unsupported labels, unsupported architectures, and JIT use should produce clear diagnostics or fatal errors.
