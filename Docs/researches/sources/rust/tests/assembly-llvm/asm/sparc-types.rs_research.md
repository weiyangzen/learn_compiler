# Research: sources/rust/tests/assembly-llvm/asm/sparc-types.rs

Purpose

This file is a inline assembly operand type and register-class codegen test. It is compiled by compiletest with assembly output enabled where declared, and its FileCheck comments pin specific backend output rather than runtime behavior.

Important APIs/Data Structures

- Crate attributes: #![feature(no_core, asm_experimental_arch)]; #![crate_type = "rlib"]; #![no_core]; #![allow(asm_sub_register, non_camel_case_types)]
- Main symbols, helper types, or generated macro cases: ptr; extern_func; extern_static; check; check_reg; sym_fn_32; sym_static; reg_i8; reg_i16; reg_i32; reg_i64; reg_ptr; o0_i8; o0_i16; plus 6 more.
- FileCheck anchors or expected output include: CHECK-LABEL: sym_fn_32:; CHECK: !APP; CHECK-NEXT: call extern_func; CHECK-NEXT: !NO_APP; CHECK-LABEL: sym_static:; CHECK: !APP; CHECK-NEXT: call extern_static; CHECK-NEXT: !NO_APP; CHECK-LABEL: reg_i8:; CHECK: !APP; plus 38 more.

Control Flow

Compiletest applies the directives, builds the crate for the selected revision/target, emits assembly when requested, and checks the emitted text against the embedded `CHECK` comments. The Rust code is deliberately small or macro-generated so backend lowering of the named symbols is the primary observable behavior. Where functions call intrinsics, inline assembly, extern ABI hooks, or `black_box`, those calls exist to force stable assembly shapes for the check patterns.

Dependencies

imports use minicore::*;; extern declarations/ABIs such as extern "C" {; compiletest `add-minicore` support.

Integration Points

This file integrates with Rust's `tests/assembly-llvm` suite and therefore with compiletest/FileCheck. It protects codegen contracts for the named target or feature area and will fail when rustc, LLVM, target ABI lowering, inline-asm formatting, or debug-info emission changes the checked assembly.

Risks

Assembly tests are sensitive to backend instruction selection, target feature defaults, LLVM version changes, assembler syntax, and platform-specific symbol decoration. Overly strict `CHECK-NEXT` patterns can reject valid scheduling changes, while broad regexes can miss semantic regressions. Target gating in directives is part of the test contract; running without the required LLVM component or target support will skip or fail independently of Rust code behavior.

Test/Build Signals

- Directives: //@ add-minicore; //@ revisions: sparc sparcv8plus sparc64; //@ assembly-output: emit-asm; //@[sparc] compile-flags: --target sparc-unknown-none-elf; //@[sparc] needs-llvm-components: sparc; //@[sparcv8plus] compile-flags: --target sparc-unknown-linux-gnu; //@[sparcv8plus] needs-llvm-components: sparc; //@[sparc64] compile-flags: --target sparc64-unknown-linux-gnu; //@[sparc64] needs-llvm-components: sparc; //@ compile-flags: -Zmerge-functions=disabled
- Revisions: //@ revisions: sparc sparcv8plus sparc64
- Compile flags: //@[sparc] compile-flags: --target sparc-unknown-none-elf; //@[sparcv8plus] compile-flags: --target sparc-unknown-linux-gnu; //@[sparc64] compile-flags: --target sparc64-unknown-linux-gnu; //@ compile-flags: -Zmerge-functions=disabled
- Target/support gates: //@[sparc] needs-llvm-components: sparc; //@[sparcv8plus] needs-llvm-components: sparc; //@[sparc64] needs-llvm-components: sparc
