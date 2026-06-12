# Research: sources/rustc_codegen_gcc/src/asm.rs

## Purpose
This module lowers Rust inline and global assembly operands/templates into gccjit extended assembly and top-level assembly, reconciling Rust asm semantics with GCC's operand and constraint model.

## Important APIs/Data Structures
`AsmOutOperand` records Rust operand index, GCC constraint, early/late/readwrite state, temp lvalue, and optional output place. `AsmInOperand` records Rust operand index, constraint, and rvalue. `ConstraintOrRegister` distinguishes register classes from explicit registers. Implementations of `AsmBuilderMethods` and `AsmCodegenMethods` provide inline asm, global asm, and mangled-name support. Helper functions include `reg_to_gcc`, `explicit_reg_to_gcc`, `reg_class_to_gcc`, `dummy_output_type`, `modifier_to_gcc`, and `estimate_template_length`.

## Control Flow
`codegen_inline_asm` rejects unwinding asm, determines architecture and AT&T syntax, then processes operands in passes. First it creates normal output temps and class-based inputs, tracks constants, labels, and clobbers. Second it creates explicit register variables immediately before asm and handles symbols. Third it builds an escaped GCC template with Rust operand placeholders remapped to GCC output/input/label indices. It emits gccjit extended asm or asm-goto, adds operands/clobbers/options, emits unreachable for noreturn, then stores temp outputs into Rust places. `codegen_global_asm` builds top-level asm, injects const/symbol operands, strips `//` inline comments, forces `.text`, checks nul bytes, and calls `add_top_level_asm`.

## Dependencies
It depends on gccjit extended asm APIs, rustc inline/global asm operand enums, rustc target register classes, backend builder/context/callee helpers, layout conversion, and backend diagnostics for nul bytes and unwinding inline asm.

## Integration Points
Rust MIR codegen calls `codegen_inline_asm` for `asm!`; crate/module codegen calls `codegen_global_asm` for global assembly. `test.rs` has an `asm_tests` runner for upstream assembly tests, and general rustc tests can exercise this path.

## Risks
This is a high-risk translation layer because GCC and Rust operand indexing differ, clobbers differ, and explicit register support requires local register variables with strict instruction ordering. Several architectures have `unimplemented!`, `unreachable!`, or FIXME paths. Unsupported register feature filtering is heuristic for clobber ABI. Template escaping and modifier mapping must remain synchronized with rustc and GCC behavior. Nul bytes are rejected because gccjit uses C strings.

## Test/Build Signals
Passing inline/global asm compiletests and architecture-specific assembly tests are the strongest signals. Failures may appear as wrong operand substitution, rejected GCC constraints, clobbered input registers, invalid syntax mode switching, or runtime register corruption.
