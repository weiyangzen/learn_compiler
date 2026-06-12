# Research: sources/rust/tests/assembly-llvm/asm/mips-types.rs

Purpose

This file is a inline assembly operand type and register-class codegen test. It is compiled by compiletest with assembly output enabled where declared, and its FileCheck comments pin specific backend output rather than runtime behavior.

Important APIs/Data Structures

- Crate attributes: #![feature(no_core, asm_experimental_arch)]; #![crate_type = "rlib"]; #![no_core]; #![allow(asm_sub_register, non_camel_case_types)]
- Main symbols, helper types, or generated macro cases: ptr; extern_func; extern_static; check; check_reg; sym_static_32; sym_fn_32; sym_static_64; sym_fn_64; reg_f32; f0_f32; reg_f32_64; f0_f32_64; reg_f64; plus 15 more.
- FileCheck anchors or expected output include: CHECK-LABEL: reg_f32:; CHECK: #APP; CHECK: mov.s $f{{[0-9]+}}, $f{{[0-9]+}}; CHECK: #NO_APP; CHECK-LABEL: f0_f32:; CHECK: #APP; CHECK: mov.s $f0, $f0; CHECK: #NO_APP; CHECK-LABEL: reg_f32_64:; CHECK: #APP; plus 62 more.

Control Flow

Compiletest applies the directives, builds the crate for the selected revision/target, emits assembly when requested, and checks the emitted text against the embedded `CHECK` comments. The Rust code is deliberately small or macro-generated so backend lowering of the named symbols is the primary observable behavior. Where functions call intrinsics, inline assembly, extern ABI hooks, or `black_box`, those calls exist to force stable assembly shapes for the check patterns.

Dependencies

imports use minicore::*;; extern declarations/ABIs such as extern "C" {; compiletest `add-minicore` support.

Integration Points

This file integrates with Rust's `tests/assembly-llvm` suite and therefore with compiletest/FileCheck. It protects codegen contracts for the named target or feature area and will fail when rustc, LLVM, target ABI lowering, inline-asm formatting, or debug-info emission changes the checked assembly.

Risks

Assembly tests are sensitive to backend instruction selection, target feature defaults, LLVM version changes, assembler syntax, and platform-specific symbol decoration. Overly strict `CHECK-NEXT` patterns can reject valid scheduling changes, while broad regexes can miss semantic regressions. Target gating in directives is part of the test contract; running without the required LLVM component or target support will skip or fail independently of Rust code behavior.

Test/Build Signals

- Directives: //@ add-minicore; //@ revisions: mips32 mips64; //@ assembly-output: emit-asm; //@[mips32] compile-flags: --target mips-unknown-linux-gnu; //@[mips32] needs-llvm-components: mips; //@[mips64] compile-flags: --target mips64-unknown-linux-gnuabi64; //@[mips64] needs-llvm-components: mips; //@ compile-flags: -Zmerge-functions=disabled
- Revisions: //@ revisions: mips32 mips64
- Compile flags: //@[mips32] compile-flags: --target mips-unknown-linux-gnu; //@[mips64] compile-flags: --target mips64-unknown-linux-gnuabi64; //@ compile-flags: -Zmerge-functions=disabled
- Target/support gates: //@[mips32] needs-llvm-components: mips; //@[mips64] needs-llvm-components: mips
