# Research: sources/rust/tests/assembly-llvm/bpf_unaligned.rs

Purpose

This file is a pointer alignment codegen test. It is compiled by compiletest with assembly output enabled where declared, and its FileCheck comments pin specific backend output rather than runtime behavior.

Important APIs/Data Structures

- Crate attributes: #![feature(no_core)]; #![crate_type = "rlib"]; #![no_core]
- Main symbols, helper types, or generated macro cases: test_load_i64; test_store_i64
- FileCheck anchors or expected output include: CHECK-LABEL: test_load_i64:; CHECK:       r0 = *(u64 *)(r1 + 0); CHECK-LABEL: test_store_i64:; CHECK:       *(u64 *)(r1 + 0) = r2

Control Flow

Compiletest applies the directives, builds the crate for the selected revision/target, emits assembly when requested, and checks the emitted text against the embedded `CHECK` comments. The Rust code is deliberately small or macro-generated so backend lowering of the named symbols is the primary observable behavior. Where functions call intrinsics, inline assembly, extern ABI hooks, or `black_box`, those calls exist to force stable assembly shapes for the check patterns.

Dependencies

imports use minicore::*;; compiletest `add-minicore` support.

Integration Points

This file integrates with Rust's `tests/assembly-llvm` suite and therefore with compiletest/FileCheck. It protects codegen contracts for the named target or feature area and will fail when rustc, LLVM, target ABI lowering, inline-asm formatting, or debug-info emission changes the checked assembly.

Risks

Assembly tests are sensitive to backend instruction selection, target feature defaults, LLVM version changes, assembler syntax, and platform-specific symbol decoration. Overly strict `CHECK-NEXT` patterns can reject valid scheduling changes, while broad regexes can miss semantic regressions. Target gating in directives is part of the test contract; running without the required LLVM component or target support will skip or fail independently of Rust code behavior.

Test/Build Signals

- Directives: //@ add-minicore; //@ assembly-output: emit-asm; //@ compile-flags: --target bpfel-unknown-none -C target_feature=+allows-misaligned-mem-access; //@ min-llvm-version: 22; //@ needs-llvm-components: bpf
- Revisions: None explicit in this file.
- Compile flags: //@ compile-flags: --target bpfel-unknown-none -C target_feature=+allows-misaligned-mem-access
- Target/support gates: //@ min-llvm-version: 22; //@ needs-llvm-components: bpf
