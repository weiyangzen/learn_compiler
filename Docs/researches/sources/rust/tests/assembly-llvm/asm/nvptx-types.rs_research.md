# Research: sources/rust/tests/assembly-llvm/asm/nvptx-types.rs

Purpose

This file is a inline assembly operand type and register-class codegen test. It is compiled by compiletest with assembly output enabled where declared, and its FileCheck comments pin specific backend output rather than runtime behavior.

Important APIs/Data Structures

- Crate attributes: #![feature(no_core, asm_experimental_arch)]; #![crate_type = "rlib"]; #![no_core]
- Main symbols, helper types, or generated macro cases: ptr; variables; extern_func; sym_fn; check; reg16_i8; reg16_i16; reg32_i8; reg32_i16; reg32_i32; reg32_f32; reg64_i8; reg64_i16; reg64_i32; plus 4 more.
- FileCheck anchors or expected output include: CHECK-LABEL: .visible .func sym_fn(); CHECK: // begin inline asm; CHECK: call extern_func;; CHECK: // end inline asm; CHECK-LABEL: .visible .func (.param .b32 func_retval0) reg16_i8; CHECK: // begin inline asm; CHECK: mov.i16 %{{[a-z0-9]+}}, %{{[a-z0-9]+}};; CHECK: // end inline asm; CHECK-LABEL: .visible .func (.param .b32 func_retval0) reg16_i16; CHECK: // begin inline asm; plus 46 more.

Control Flow

Compiletest applies the directives, builds the crate for the selected revision/target, emits assembly when requested, and checks the emitted text against the embedded `CHECK` comments. The Rust code is deliberately small or macro-generated so backend lowering of the named symbols is the primary observable behavior. Where functions call intrinsics, inline assembly, extern ABI hooks, or `black_box`, those calls exist to force stable assembly shapes for the check patterns.

Dependencies

imports use minicore::*;; compiletest `add-minicore` support.

Integration Points

This file integrates with Rust's `tests/assembly-llvm` suite and therefore with compiletest/FileCheck. It protects codegen contracts for the named target or feature area and will fail when rustc, LLVM, target ABI lowering, inline-asm formatting, or debug-info emission changes the checked assembly.

Risks

Assembly tests are sensitive to backend instruction selection, target feature defaults, LLVM version changes, assembler syntax, and platform-specific symbol decoration. Overly strict `CHECK-NEXT` patterns can reject valid scheduling changes, while broad regexes can miss semantic regressions. Target gating in directives is part of the test contract; running without the required LLVM component or target support will skip or fail independently of Rust code behavior.

Test/Build Signals

- Directives: //@ add-minicore; //@ assembly-output: emit-asm; //@ compile-flags: --target nvptx64-nvidia-cuda; //@ needs-llvm-components: nvptx
- Revisions: None explicit in this file.
- Compile flags: //@ compile-flags: --target nvptx64-nvidia-cuda
- Target/support gates: //@ needs-llvm-components: nvptx
