# Research: sources/rust/tests/assembly-llvm/asm/aarch64-el2vmsa.rs

Purpose

This file is a AArch64 EL2 system-register inline assembly test. It is compiled by compiletest with assembly output enabled where declared, and its FileCheck comments pin specific backend output rather than runtime behavior.

Important APIs/Data Structures

- Crate attributes: #![feature(no_core)]; #![crate_type = "rlib"]; #![no_core]
- Main symbols, helper types, or generated macro cases: ttbr0_el2; vttbr_el2
- FileCheck anchors or expected output include: CHECK-LABEL: ttbr0_el2:; CHECK: //APP; CHECK-NEXT: msr TTBR0_EL2, x0; CHECK-NEXT: //NO_APP; CHECK-LABEL: vttbr_el2:; CHECK: //APP; CHECK-NEXT: msr VTTBR_EL2, x0; CHECK-NEXT: //NO_APP

Control Flow

Compiletest applies the directives, builds the crate for the selected revision/target, emits assembly when requested, and checks the emitted text against the embedded `CHECK` comments. The Rust code is deliberately small or macro-generated so backend lowering of the named symbols is the primary observable behavior. Where functions call intrinsics, inline assembly, extern ABI hooks, or `black_box`, those calls exist to force stable assembly shapes for the check patterns.

Dependencies

imports use minicore::*;; compiletest `add-minicore` support.

Integration Points

This file integrates with Rust's `tests/assembly-llvm` suite and therefore with compiletest/FileCheck. It protects codegen contracts for the named target or feature area and will fail when rustc, LLVM, target ABI lowering, inline-asm formatting, or debug-info emission changes the checked assembly.

Risks

Assembly tests are sensitive to backend instruction selection, target feature defaults, LLVM version changes, assembler syntax, and platform-specific symbol decoration. Overly strict `CHECK-NEXT` patterns can reject valid scheduling changes, while broad regexes can miss semantic regressions. Target gating in directives is part of the test contract; running without the required LLVM component or target support will skip or fail independently of Rust code behavior.

Test/Build Signals

- Directives: //@ add-minicore; //@ assembly-output: emit-asm; //@ compile-flags: --target aarch64-unknown-linux-gnu; //@ needs-llvm-components: aarch64
- Revisions: None explicit in this file.
- Compile flags: //@ compile-flags: --target aarch64-unknown-linux-gnu
- Target/support gates: //@ needs-llvm-components: aarch64
