# Research: sources/rust/tests/assembly-llvm/asm/arm-types.rs

Purpose

This file is a inline assembly operand type and register-class codegen test. It is compiled by compiletest with assembly output enabled where declared, and its FileCheck comments pin specific backend output rather than runtime behavior.

Important APIs/Data Structures

- Crate attributes: #![feature(no_core, repr_simd, f16)]; #![crate_type = "rlib"]; #![no_core]; #![allow(asm_sub_register, non_camel_case_types)]
- Main symbols, helper types, or generated macro cases: ptr; i8x8; i16x4; i32x2; i64x1; f16x4; f32x2; i8x16; i16x8; i32x4; i64x2; f16x8; f32x4; extern_func; plus 85 more.
- FileCheck anchors or expected output include: CHECK-LABEL: sym_fn:; CHECK: @APP; CHECK: bl extern_func; CHECK: @NO_APP; CHECK-LABEL: sym_static:; CHECK: @APP; CHECK: adr r0, extern_static; CHECK: @NO_APP; CHECK-LABEL: issue_82052; CHECK: push {{.*}}lr; plus 110 more.

Control Flow

Compiletest applies the directives, builds the crate for the selected revision/target, emits assembly when requested, and checks the emitted text against the embedded `CHECK` comments. The Rust code is deliberately small or macro-generated so backend lowering of the named symbols is the primary observable behavior. Where functions call intrinsics, inline assembly, extern ABI hooks, or `black_box`, those calls exist to force stable assembly shapes for the check patterns.

Dependencies

imports use minicore::*;; extern declarations/ABIs such as extern "C" {; compiletest `add-minicore` support.

Integration Points

This file integrates with Rust's `tests/assembly-llvm` suite and therefore with compiletest/FileCheck. It protects codegen contracts for the named target or feature area and will fail when rustc, LLVM, target ABI lowering, inline-asm formatting, or debug-info emission changes the checked assembly.

Risks

Assembly tests are sensitive to backend instruction selection, target feature defaults, LLVM version changes, assembler syntax, and platform-specific symbol decoration. Overly strict `CHECK-NEXT` patterns can reject valid scheduling changes, while broad regexes can miss semantic regressions. Target gating in directives is part of the test contract; running without the required LLVM component or target support will skip or fail independently of Rust code behavior.

Test/Build Signals

- Directives: //@ add-minicore; //@ revisions: base d32 neon; //@ assembly-output: emit-asm; //@ compile-flags: --target armv7-unknown-linux-gnueabihf; //@ compile-flags: -C opt-level=0; //@ compile-flags: -Zmerge-functions=disabled; //@[d32] compile-flags: -C target-feature=+d32; //@[neon] compile-flags: -C target-feature=+neon --cfg d32; //@[neon] filecheck-flags: --check-prefix d32; //@ needs-llvm-components: arm
- Revisions: //@ revisions: base d32 neon
- Compile flags: //@ compile-flags: --target armv7-unknown-linux-gnueabihf; //@ compile-flags: -C opt-level=0; //@ compile-flags: -Zmerge-functions=disabled; //@[d32] compile-flags: -C target-feature=+d32; //@[neon] compile-flags: -C target-feature=+neon --cfg d32
- Target/support gates: //@ needs-llvm-components: arm
