# Research: sources/rust/tests/assembly-llvm/asm/wasm-types.rs

Purpose

This file is a inline assembly operand type and register-class codegen test. It is compiled by compiletest with assembly output enabled where declared, and its FileCheck comments pin specific backend output rather than runtime behavior.

Important APIs/Data Structures

- Crate attributes: #![feature(no_core, asm_experimental_arch)]; #![crate_type = "rlib"]; #![no_core]
- Main symbols, helper types, or generated macro cases: ptr; extern_func; extern_static; sym_fn; sym_static; check; i8_i32; i16_i32; i32_i32; i8_i64; i16_i64; i32_i64; i64_i64; f32_f32; plus 2 more.
- FileCheck anchors or expected output include: CHECK-LABEL: sym_fn:; CHECK: #APP; CHECK: call extern_func; CHECK: #NO_APP; CHECK-LABEL: sym_static; CHECK: #APP; CHECK: i32.const 42; CHECK: i32.store extern_static; CHECK: #NO_APP; CHECK-LABEL: i8_i32:; plus 59 more.

Control Flow

Compiletest applies the directives, builds the crate for the selected revision/target, emits assembly when requested, and checks the emitted text against the embedded `CHECK` comments. The Rust code is deliberately small or macro-generated so backend lowering of the named symbols is the primary observable behavior. Where functions call intrinsics, inline assembly, extern ABI hooks, or `black_box`, those calls exist to force stable assembly shapes for the check patterns.

Dependencies

imports use minicore::*;; extern declarations/ABIs such as extern "C" {; compiletest `add-minicore` support.

Integration Points

This file integrates with Rust's `tests/assembly-llvm` suite and therefore with compiletest/FileCheck. It protects codegen contracts for the named target or feature area and will fail when rustc, LLVM, target ABI lowering, inline-asm formatting, or debug-info emission changes the checked assembly.

Risks

Assembly tests are sensitive to backend instruction selection, target feature defaults, LLVM version changes, assembler syntax, and platform-specific symbol decoration. Overly strict `CHECK-NEXT` patterns can reject valid scheduling changes, while broad regexes can miss semantic regressions. Target gating in directives is part of the test contract; running without the required LLVM component or target support will skip or fail independently of Rust code behavior.

Test/Build Signals

- Directives: //@ add-minicore; //@ assembly-output: emit-asm; //@ compile-flags: --target wasm32-unknown-unknown; //@ needs-llvm-components: webassembly
- Revisions: None explicit in this file.
- Compile flags: //@ compile-flags: --target wasm32-unknown-unknown
- Target/support gates: //@ needs-llvm-components: webassembly
