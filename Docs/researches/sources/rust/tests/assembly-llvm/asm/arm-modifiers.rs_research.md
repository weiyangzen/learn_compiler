# Research: sources/rust/tests/assembly-llvm/asm/arm-modifiers.rs

Purpose

This file is a inline assembly register modifier codegen test. It is compiled by compiletest with assembly output enabled where declared, and its FileCheck comments pin specific backend output rather than runtime behavior.

Important APIs/Data Structures

- Crate attributes: #![feature(no_core, repr_simd)]; #![crate_type = "rlib"]; #![no_core]; #![allow(asm_sub_register, non_camel_case_types)]
- Main symbols, helper types, or generated macro cases: f32x4; check; reg; sreg; sreg_low16; dreg; dreg_low16; dreg_low8; qreg; qreg_e; qreg_f; qreg_low8; qreg_low8_e; qreg_low8_f; plus 3 more.
- FileCheck anchors or expected output include: CHECK-LABEL: reg:; CHECK: @APP; CHECK: mov r0, r0; CHECK: @NO_APP; CHECK-LABEL: sreg:; CHECK: @APP; CHECK: vmov.f32 s0, s0; CHECK: @NO_APP; CHECK-LABEL: sreg_low16:; CHECK: @APP; plus 50 more.

Control Flow

Compiletest applies the directives, builds the crate for the selected revision/target, emits assembly when requested, and checks the emitted text against the embedded `CHECK` comments. The Rust code is deliberately small or macro-generated so backend lowering of the named symbols is the primary observable behavior. Where functions call intrinsics, inline assembly, extern ABI hooks, or `black_box`, those calls exist to force stable assembly shapes for the check patterns.

Dependencies

imports use minicore::*;; extern declarations/ABIs such as // -Copt-level=3 and extern "C" guarantee that the selected register is always r0/s0/d0/q0; pub unsafe extern "C" fn $func() -> $ty {; compiletest `add-minicore` support.

Integration Points

This file integrates with Rust's `tests/assembly-llvm` suite and therefore with compiletest/FileCheck. It protects codegen contracts for the named target or feature area and will fail when rustc, LLVM, target ABI lowering, inline-asm formatting, or debug-info emission changes the checked assembly.

Risks

Assembly tests are sensitive to backend instruction selection, target feature defaults, LLVM version changes, assembler syntax, and platform-specific symbol decoration. Overly strict `CHECK-NEXT` patterns can reject valid scheduling changes, while broad regexes can miss semantic regressions. Target gating in directives is part of the test contract; running without the required LLVM component or target support will skip or fail independently of Rust code behavior.

Test/Build Signals

- Directives: //@ add-minicore; //@ assembly-output: emit-asm; //@ compile-flags: -Copt-level=3 -C panic=abort; //@ compile-flags: --target armv7-unknown-linux-gnueabihf; //@ compile-flags: -C target-feature=+neon; //@ compile-flags: -Zmerge-functions=disabled; //@ needs-llvm-components: arm
- Revisions: None explicit in this file.
- Compile flags: //@ compile-flags: -Copt-level=3 -C panic=abort; //@ compile-flags: --target armv7-unknown-linux-gnueabihf; //@ compile-flags: -C target-feature=+neon; //@ compile-flags: -Zmerge-functions=disabled
- Target/support gates: //@ needs-llvm-components: arm
