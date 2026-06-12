# Research: sources/rust/tests/assembly-llvm/asm/powerpc-types.rs

Purpose

This file is a inline assembly operand type and register-class codegen test. It is compiled by compiletest with assembly output enabled where declared, and its FileCheck comments pin specific backend output rather than runtime behavior.

Important APIs/Data Structures

- Crate attributes: #![feature(no_core, repr_simd, asm_experimental_arch)]; #![crate_type = "rlib"]; #![no_core]; #![allow(asm_sub_register, non_camel_case_types)]
- Main symbols, helper types, or generated macro cases: ptr; i8x16; i16x8; i32x4; i64x2; f32x4; f64x2; extern_func; extern_static; check; check_reg; reg_i8; reg_i16; reg_i32; plus 67 more.
- FileCheck anchors or expected output include: CHECK-LABEL: reg_i8:; CHECK: #APP; CHECK: mr {{[0-9]+}}, {{[0-9]+}}; CHECK: #NO_APP; CHECK-LABEL: reg_i16:; CHECK: #APP; CHECK: mr {{[0-9]+}}, {{[0-9]+}}; CHECK: #NO_APP; CHECK-LABEL: reg_i32:; CHECK: #APP; plus 62 more.

Control Flow

Compiletest applies the directives, builds the crate for the selected revision/target, emits assembly when requested, and checks the emitted text against the embedded `CHECK` comments. The Rust code is deliberately small or macro-generated so backend lowering of the named symbols is the primary observable behavior. Where functions call intrinsics, inline assembly, extern ABI hooks, or `black_box`, those calls exist to force stable assembly shapes for the check patterns.

Dependencies

imports use minicore::*;; extern declarations/ABIs such as extern "C" {; compiletest `add-minicore` support.

Integration Points

This file integrates with Rust's `tests/assembly-llvm` suite and therefore with compiletest/FileCheck. It protects codegen contracts for the named target or feature area and will fail when rustc, LLVM, target ABI lowering, inline-asm formatting, or debug-info emission changes the checked assembly.

Risks

Assembly tests are sensitive to backend instruction selection, target feature defaults, LLVM version changes, assembler syntax, and platform-specific symbol decoration. Overly strict `CHECK-NEXT` patterns can reject valid scheduling changes, while broad regexes can miss semantic regressions. Target gating in directives is part of the test contract; running without the required LLVM component or target support will skip or fail independently of Rust code behavior.

Test/Build Signals

- Directives: //@ add-minicore; //@ revisions: powerpc powerpc_altivec powerpc_vsx powerpc64 powerpc64_vsx; //@ assembly-output: emit-asm; //@[powerpc] compile-flags: --target powerpc-unknown-linux-gnu; //@[powerpc] needs-llvm-components: powerpc; //@[powerpc_altivec] compile-flags: --target powerpc-unknown-linux-gnu -C target-feature=+altivec --cfg altivec; //@[powerpc_altivec] needs-llvm-components: powerpc; //@[powerpc_vsx] compile-flags: --target powerpc-unknown-linux-gnu -C target-feature=+altivec,+vsx --cfg altivec --cfg vsx; //@[powerpc_vsx] needs-llvm-components: powerpc; //@[powerpc64] compile-flags: --target powerpc64-unknown-linux-gnu --cfg altivec; //@[powerpc64] needs-llvm-components: powerpc; //@[powerpc64_vsx] compile-flags: --target powerpc64-unknown-linux-gnu -C target-feature=+vsx --cfg altivec --cfg vsx; plus 2 more.
- Revisions: //@ revisions: powerpc powerpc_altivec powerpc_vsx powerpc64 powerpc64_vsx
- Compile flags: //@[powerpc] compile-flags: --target powerpc-unknown-linux-gnu; //@[powerpc_altivec] compile-flags: --target powerpc-unknown-linux-gnu -C target-feature=+altivec --cfg altivec; //@[powerpc_vsx] compile-flags: --target powerpc-unknown-linux-gnu -C target-feature=+altivec,+vsx --cfg altivec --cfg vsx; //@[powerpc64] compile-flags: --target powerpc64-unknown-linux-gnu --cfg altivec; //@[powerpc64_vsx] compile-flags: --target powerpc64-unknown-linux-gnu -C target-feature=+vsx --cfg altivec --cfg vsx; //@ compile-flags: -Zmerge-functions=disabled
- Target/support gates: //@[powerpc] needs-llvm-components: powerpc; //@[powerpc_altivec] needs-llvm-components: powerpc; //@[powerpc_vsx] needs-llvm-components: powerpc; //@[powerpc64] needs-llvm-components: powerpc; //@[powerpc64_vsx] needs-llvm-components: powerpc
