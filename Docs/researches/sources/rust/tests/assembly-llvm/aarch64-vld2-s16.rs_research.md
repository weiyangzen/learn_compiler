# Research: sources/rust/tests/assembly-llvm/aarch64-vld2-s16.rs

Purpose

This file is a AArch64 assembly codegen regression test. It is compiled by compiletest with assembly output enabled where declared, and its FileCheck comments pin specific backend output rather than runtime behavior.

Important APIs/Data Structures

- Crate attributes: #![feature(repr_simd, portable_simd, core_intrinsics, f16, f128)]; #![crate_type = "lib"]; #![allow(non_camel_case_types)]
- Main symbols, helper types, or generated macro cases: and; vld2_s16_old; vld2_s16_new; V; W; SimdShuffleIdx
- FileCheck anchors or expected output include: CHECK-LABEL: vld2_s16_old; CHECK: .cfi_startproc; CHECK-NEXT: ld2 { v0.4h, v1.4h }, [x0]; CHECK-NEXT: ret; CHECK-LABEL: vld2_s16_new; CHECK: .cfi_startproc; CHECK-NEXT: ld2 { v0.4h, v1.4h }, [x0]; CHECK-NEXT: ret

Control Flow

Compiletest applies the directives, builds the crate for the selected revision/target, emits assembly when requested, and checks the emitted text against the embedded `CHECK` comments. The Rust code is deliberately small or macro-generated so backend lowering of the named symbols is the primary observable behavior. Where functions call intrinsics, inline assembly, extern ABI hooks, or `black_box`, those calls exist to force stable assembly shapes for the check patterns.

Dependencies

imports use std::mem::transmute;; use std::simd::Simd;; extern declarations/ABIs such as unsafe extern "C" fn vld2_s16_old(ptr: *const i16) -> std::arch::aarch64::int16x4x2_t {; unsafe extern "C" fn vld2_s16_new(a: *const i16) -> std::arch::aarch64::int16x4x2_t {.

Integration Points

This file integrates with Rust's `tests/assembly-llvm` suite and therefore with compiletest/FileCheck. It protects codegen contracts for the named target or feature area and will fail when rustc, LLVM, target ABI lowering, inline-asm formatting, or debug-info emission changes the checked assembly.

Risks

Assembly tests are sensitive to backend instruction selection, target feature defaults, LLVM version changes, assembler syntax, and platform-specific symbol decoration. Overly strict `CHECK-NEXT` patterns can reject valid scheduling changes, while broad regexes can miss semantic regressions. Target gating in directives is part of the test contract; running without the required LLVM component or target support will skip or fail independently of Rust code behavior.

Test/Build Signals

- Directives: //@ assembly-output: emit-asm; //@ compile-flags: -Copt-level=3; //@ only-aarch64-unknown-linux-gnu
- Revisions: None explicit in this file.
- Compile flags: //@ compile-flags: -Copt-level=3
- Target/support gates: //@ only-aarch64-unknown-linux-gnu
