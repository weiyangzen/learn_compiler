# Research: sources/rust/tests/assembly-llvm/asm/x86-types.rs

Purpose

This file is a inline assembly operand type and register-class codegen test. It is compiled by compiletest with assembly output enabled where declared, and its FileCheck comments pin specific backend output rather than runtime behavior.

Important APIs/Data Structures

- Crate attributes: #![feature(no_core, repr_simd, f16, f128)]; #![crate_type = "rlib"]; #![no_core]; #![allow(asm_sub_register, non_camel_case_types)]
- Main symbols, helper types, or generated macro cases: ptr; i8x16; i16x8; i32x4; i64x2; f16x8; f32x4; f64x2; i8x32; i16x16; i32x8; i64x4; f16x16; f32x8; plus 174 more.
- FileCheck anchors or expected output include: CHECK-LABEL: sym_fn:; CHECK: #APP; CHECK: call extern_func; CHECK: #NO_APP; CHECK-LABEL: sym_static:; CHECK: #APP; CHECK: mov al, byte ptr [extern_static]; CHECK: #NO_APP; CHECK-LABEL: reg_i16:; CHECK: #APP; plus 596 more.

Control Flow

Compiletest applies the directives, builds the crate for the selected revision/target, emits assembly when requested, and checks the emitted text against the embedded `CHECK` comments. The Rust code is deliberately small or macro-generated so backend lowering of the named symbols is the primary observable behavior. Where functions call intrinsics, inline assembly, extern ABI hooks, or `black_box`, those calls exist to force stable assembly shapes for the check patterns.

Dependencies

imports use minicore::*;; extern declarations/ABIs such as extern "C" {; compiletest `add-minicore` support.

Integration Points

This file integrates with Rust's `tests/assembly-llvm` suite and therefore with compiletest/FileCheck. It protects codegen contracts for the named target or feature area and will fail when rustc, LLVM, target ABI lowering, inline-asm formatting, or debug-info emission changes the checked assembly.

Risks

Assembly tests are sensitive to backend instruction selection, target feature defaults, LLVM version changes, assembler syntax, and platform-specific symbol decoration. Overly strict `CHECK-NEXT` patterns can reject valid scheduling changes, while broad regexes can miss semantic regressions. Target gating in directives is part of the test contract; running without the required LLVM component or target support will skip or fail independently of Rust code behavior.

Test/Build Signals

- Directives: //@ add-minicore; //@ revisions: x86_64 i686; //@ assembly-output: emit-asm; //@[x86_64] compile-flags: --target x86_64-unknown-linux-gnu; //@[x86_64] needs-llvm-components: x86; //@[i686] compile-flags: --target i686-unknown-linux-gnu; //@[i686] needs-llvm-components: x86; //@ compile-flags: -C llvm-args=--x86-asm-syntax=intel; //@ compile-flags: -C target-feature=+avx512bw; //@ compile-flags: -Zmerge-functions=disabled
- Revisions: //@ revisions: x86_64 i686
- Compile flags: //@[x86_64] compile-flags: --target x86_64-unknown-linux-gnu; //@[i686] compile-flags: --target i686-unknown-linux-gnu; //@ compile-flags: -C llvm-args=--x86-asm-syntax=intel; //@ compile-flags: -C target-feature=+avx512bw; //@ compile-flags: -Zmerge-functions=disabled
- Target/support gates: //@[x86_64] needs-llvm-components: x86; //@[i686] needs-llvm-components: x86
