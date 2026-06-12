# Research: sources/rust/tests/assembly-llvm/asm/hexagon-types.rs

Purpose

This file is a inline assembly operand type and register-class codegen test. It is compiled by compiletest with assembly output enabled where declared, and its FileCheck comments pin specific backend output rather than runtime behavior.

Important APIs/Data Structures

- Crate attributes: #![feature(no_core, repr_simd, asm_experimental_arch)]; #![crate_type = "rlib"]; #![no_core]; #![allow(asm_sub_register, non_camel_case_types)]
- Main symbols, helper types, or generated macro cases: ptr; i32x32; i32x64; extern_func; extern_static; check; check_reg; sym_static; sym_fn; packet; reg_ptr; reg_f32; reg_i32; reg_i8; plus 14 more.
- FileCheck anchors or expected output include: CHECK-LABEL: sym_static:; CHECK: InlineAsm Start; CHECK: r0 = {{#+}}extern_static; CHECK: InlineAsm End; CHECK-LABEL: sym_fn:; CHECK: InlineAsm Start; CHECK: r0 = {{#+}}extern_func; CHECK: InlineAsm End; CHECK-LABEL: packet:; CHECK: InlineAsm Start; plus 77 more.

Control Flow

Compiletest applies the directives, builds the crate for the selected revision/target, emits assembly when requested, and checks the emitted text against the embedded `CHECK` comments. The Rust code is deliberately small or macro-generated so backend lowering of the named symbols is the primary observable behavior. Where functions call intrinsics, inline assembly, extern ABI hooks, or `black_box`, those calls exist to force stable assembly shapes for the check patterns.

Dependencies

imports use minicore::*;; extern declarations/ABIs such as extern "C" {; compiletest `add-minicore` support.

Integration Points

This file integrates with Rust's `tests/assembly-llvm` suite and therefore with compiletest/FileCheck. It protects codegen contracts for the named target or feature area and will fail when rustc, LLVM, target ABI lowering, inline-asm formatting, or debug-info emission changes the checked assembly.

Risks

Assembly tests are sensitive to backend instruction selection, target feature defaults, LLVM version changes, assembler syntax, and platform-specific symbol decoration. Overly strict `CHECK-NEXT` patterns can reject valid scheduling changes, while broad regexes can miss semantic regressions. Target gating in directives is part of the test contract; running without the required LLVM component or target support will skip or fail independently of Rust code behavior.

Test/Build Signals

- Directives: //@ add-minicore; //@ assembly-output: emit-asm; //@ compile-flags: --target hexagon-unknown-linux-musl; //@ compile-flags: -C target-feature=+hvx-length128b; //@ compile-flags: -Zmerge-functions=disabled; //@ needs-llvm-components: hexagon
- Revisions: None explicit in this file.
- Compile flags: //@ compile-flags: --target hexagon-unknown-linux-musl; //@ compile-flags: -C target-feature=+hvx-length128b; //@ compile-flags: -Zmerge-functions=disabled
- Target/support gates: //@ needs-llvm-components: hexagon
