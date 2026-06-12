# Research: sources/rust/tests/assembly-llvm/aarch64-arm-load-store.rs

Purpose

This file is a AArch64 assembly codegen regression test. It is compiled by compiletest with assembly output enabled where declared, and its FileCheck comments pin specific backend output rather than runtime behavior.

Important APIs/Data Structures

- Crate attributes: #![crate_type = "lib"]; #![cfg_attr(target_arch = "arm", feature(arm_target_feature, stdarch_arm_neon_intrinsics))]
- Main symbols, helper types, or generated macro cases: test_vld3q_f32; test_vld3q_s32; test_vld3q_u32
- FileCheck anchors or expected output include: None explicit in this file.

Control Flow

Compiletest applies the directives, builds the crate for the selected revision/target, emits assembly when requested, and checks the emitted text against the embedded `CHECK` comments. The Rust code is deliberately small or macro-generated so backend lowering of the named symbols is the primary observable behavior. Where functions call intrinsics, inline assembly, extern ABI hooks, or `black_box`, those calls exist to force stable assembly shapes for the check patterns.

Dependencies

imports use std::arch::aarch64::*;; use std::arch::arm::*;.

Integration Points

This file integrates with Rust's `tests/assembly-llvm` suite and therefore with compiletest/FileCheck. It protects codegen contracts for the named target or feature area and will fail when rustc, LLVM, target ABI lowering, inline-asm formatting, or debug-info emission changes the checked assembly.

Risks

Assembly tests are sensitive to backend instruction selection, target feature defaults, LLVM version changes, assembler syntax, and platform-specific symbol decoration. Overly strict `CHECK-NEXT` patterns can reject valid scheduling changes, while broad regexes can miss semantic regressions. Target gating in directives is part of the test contract; running without the required LLVM component or target support will skip or fail independently of Rust code behavior.

Test/Build Signals

- Directives: //@ assembly-output: emit-asm; //@ revisions: AARCH64; //@[AARCH64] compile-flags: -Copt-level=3; //@[AARCH64] only-aarch64-unknown-linux-gnu; //@ revisions: ARMV7; //@[ARMV7] compile-flags: -Copt-level=3; //@[ARMV7] only-armv7-unknown-linux-gnueabihf; //@[ARMV7] ignore-thumb; //@[ARMV7] ignore-android
- Revisions: //@ revisions: AARCH64; //@ revisions: ARMV7
- Compile flags: //@[AARCH64] compile-flags: -Copt-level=3; //@[ARMV7] compile-flags: -Copt-level=3
- Target/support gates: //@[AARCH64] only-aarch64-unknown-linux-gnu; //@[ARMV7] only-armv7-unknown-linux-gnueabihf; //@[ARMV7] ignore-thumb; //@[ARMV7] ignore-android
