# Research: sources/rust/tests/assembly-llvm/asm/s390x-types.rs

Purpose

This file is a inline assembly operand type and register-class codegen test. It is compiled by compiletest with assembly output enabled where declared, and its FileCheck comments pin specific backend output rather than runtime behavior.

Important APIs/Data Structures

- Crate attributes: #![feature(no_core, repr_simd, f16, f128)]; #![crate_type = "rlib"]; #![no_core]; #![allow(asm_sub_register, non_camel_case_types)]
- Main symbols, helper types, or generated macro cases: ptr; Simd; i8x16; i16x8; i32x4; i64x2; f16x8; f32x4; f64x2; extern_func; extern_static; check; check_reg; sym_fn_32; plus 48 more.
- FileCheck anchors or expected output include: CHECK-LABEL: sym_fn_32:; CHECK: #APP; CHECK: brasl %r14, extern_func; CHECK: #NO_APP; CHECK-LABEL: sym_static:; CHECK: #APP; CHECK: brasl %r14, extern_static; CHECK: #NO_APP; CHECK-LABEL: reg_i8:; CHECK: #APP; plus 74 more.

Control Flow

Compiletest applies the directives, builds the crate for the selected revision/target, emits assembly when requested, and checks the emitted text against the embedded `CHECK` comments. The Rust code is deliberately small or macro-generated so backend lowering of the named symbols is the primary observable behavior. Where functions call intrinsics, inline assembly, extern ABI hooks, or `black_box`, those calls exist to force stable assembly shapes for the check patterns.

Dependencies

imports use minicore::*;; extern declarations/ABIs such as extern "C" {; compiletest `add-minicore` support.

Integration Points

This file integrates with Rust's `tests/assembly-llvm` suite and therefore with compiletest/FileCheck. It protects codegen contracts for the named target or feature area and will fail when rustc, LLVM, target ABI lowering, inline-asm formatting, or debug-info emission changes the checked assembly.

Risks

Assembly tests are sensitive to backend instruction selection, target feature defaults, LLVM version changes, assembler syntax, and platform-specific symbol decoration. Overly strict `CHECK-NEXT` patterns can reject valid scheduling changes, while broad regexes can miss semantic regressions. Target gating in directives is part of the test contract; running without the required LLVM component or target support will skip or fail independently of Rust code behavior.

Test/Build Signals

- Directives: //@ add-minicore; //@ revisions: s390x s390x_vector; //@ assembly-output: emit-asm; //@[s390x] compile-flags: --target s390x-unknown-linux-gnu; //@[s390x] needs-llvm-components: systemz; //@[s390x_vector] compile-flags: --target s390x-unknown-linux-gnu -C target-feature=+vector; //@[s390x_vector] needs-llvm-components: systemz; //@ compile-flags: -Zmerge-functions=disabled
- Revisions: //@ revisions: s390x s390x_vector
- Compile flags: //@[s390x] compile-flags: --target s390x-unknown-linux-gnu; //@[s390x_vector] compile-flags: --target s390x-unknown-linux-gnu -C target-feature=+vector; //@ compile-flags: -Zmerge-functions=disabled
- Target/support gates: //@[s390x] needs-llvm-components: systemz; //@[s390x_vector] needs-llvm-components: systemz
