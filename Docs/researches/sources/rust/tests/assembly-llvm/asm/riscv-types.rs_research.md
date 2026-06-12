# Research: sources/rust/tests/assembly-llvm/asm/riscv-types.rs

Purpose

This file is a inline assembly operand type and register-class codegen test. It is compiled by compiletest with assembly output enabled where declared, and its FileCheck comments pin specific backend output rather than runtime behavior.

Important APIs/Data Structures

- Crate attributes: #![feature(no_core, f16)]; #![crate_type = "rlib"]; #![no_core]; #![allow(asm_sub_register)]
- Main symbols, helper types, or generated macro cases: ptr; extern_func; extern_static; sym_fn; sym_static; check; check_reg; reg_i8; reg_f16; reg_i16; reg_i32; reg_f32; reg_i64; reg_f64; plus 15 more.
- FileCheck anchors or expected output include: CHECK-LABEL: sym_fn:; CHECK: #APP; CHECK: call extern_func; CHECK: #NO_APP; CHECK-LABEL: sym_static:; CHECK: #APP; CHECK: auipc t0, %pcrel_hi(extern_static); CHECK: lb t0, %pcrel_lo(.Lpcrel_hi{{[0-9]+}})(t0); CHECK: #NO_APP; CHECK-LABEL: reg_i8:; plus 71 more.

Control Flow

Compiletest applies the directives, builds the crate for the selected revision/target, emits assembly when requested, and checks the emitted text against the embedded `CHECK` comments. The Rust code is deliberately small or macro-generated so backend lowering of the named symbols is the primary observable behavior. Where functions call intrinsics, inline assembly, extern ABI hooks, or `black_box`, those calls exist to force stable assembly shapes for the check patterns.

Dependencies

imports use minicore::*;; extern declarations/ABIs such as extern "C" {; compiletest `add-minicore` support.

Integration Points

This file integrates with Rust's `tests/assembly-llvm` suite and therefore with compiletest/FileCheck. It protects codegen contracts for the named target or feature area and will fail when rustc, LLVM, target ABI lowering, inline-asm formatting, or debug-info emission changes the checked assembly.

Risks

Assembly tests are sensitive to backend instruction selection, target feature defaults, LLVM version changes, assembler syntax, and platform-specific symbol decoration. Overly strict `CHECK-NEXT` patterns can reject valid scheduling changes, while broad regexes can miss semantic regressions. Target gating in directives is part of the test contract; running without the required LLVM component or target support will skip or fail independently of Rust code behavior.

Test/Build Signals

- Directives: //@ add-minicore; //@ revisions: riscv64 riscv32 riscv64-zfhmin riscv32-zfhmin riscv64-zfh riscv32-zfh; //@ assembly-output: emit-asm; //@[riscv64] compile-flags: --target riscv64imac-unknown-none-elf; //@[riscv64] needs-llvm-components: riscv; //@[riscv32] compile-flags: --target riscv32imac-unknown-none-elf; //@[riscv32] needs-llvm-components: riscv; //@[riscv64-zfhmin] compile-flags: --target riscv64imac-unknown-none-elf --cfg riscv64; //@[riscv64-zfhmin] needs-llvm-components: riscv; //@[riscv64-zfhmin] compile-flags: -C target-feature=+zfhmin; //@[riscv64-zfhmin] filecheck-flags: --check-prefix riscv64; //@[riscv32-zfhmin] compile-flags: --target riscv32imac-unknown-none-elf; plus 12 more.
- Revisions: //@ revisions: riscv64 riscv32 riscv64-zfhmin riscv32-zfhmin riscv64-zfh riscv32-zfh
- Compile flags: //@[riscv64] compile-flags: --target riscv64imac-unknown-none-elf; //@[riscv32] compile-flags: --target riscv32imac-unknown-none-elf; //@[riscv64-zfhmin] compile-flags: --target riscv64imac-unknown-none-elf --cfg riscv64; //@[riscv64-zfhmin] compile-flags: -C target-feature=+zfhmin; //@[riscv32-zfhmin] compile-flags: --target riscv32imac-unknown-none-elf; //@[riscv32-zfhmin] compile-flags: -C target-feature=+zfhmin; //@[riscv64-zfh] compile-flags: --target riscv64imac-unknown-none-elf --cfg riscv64; //@[riscv64-zfh] compile-flags: -C target-feature=+zfh; plus 4 more.
- Target/support gates: //@[riscv64] needs-llvm-components: riscv; //@[riscv32] needs-llvm-components: riscv; //@[riscv64-zfhmin] needs-llvm-components: riscv; //@[riscv32-zfhmin] needs-llvm-components: riscv; //@[riscv64-zfh] needs-llvm-components: riscv; //@[riscv32-zfh] needs-llvm-components: riscv
