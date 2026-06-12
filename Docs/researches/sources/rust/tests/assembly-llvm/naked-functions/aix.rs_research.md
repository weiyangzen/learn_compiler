# Research: sources/rust/tests/assembly-llvm/naked-functions/aix.rs

Purpose

This file is a naked function assembly test. It is compiled by compiletest with assembly output enabled where declared, and its FileCheck comments pin specific backend output rather than runtime behavior.

Important APIs/Data Structures

- Crate attributes: #![crate_type = "lib"]; #![feature(no_core, asm_experimental_arch)]; #![no_core]
- Main symbols, helper types, or generated macro cases: blr
- FileCheck anchors or expected output include: CHECK: .globl blr; CHECK-LABEL: blr:; CHECK: blr

Control Flow

Compiletest applies the directives, builds the crate for the selected revision/target, emits assembly when requested, and checks the emitted text against the embedded `CHECK` comments. The Rust code is deliberately small or macro-generated so backend lowering of the named symbols is the primary observable behavior. Where functions call intrinsics, inline assembly, extern ABI hooks, or `black_box`, those calls exist to force stable assembly shapes for the check patterns.

Dependencies

imports use minicore::*;; extern declarations/ABIs such as extern "C" fn blr() {; compiletest `add-minicore` support.

Integration Points

This file integrates with Rust's `tests/assembly-llvm` suite and therefore with compiletest/FileCheck. It protects codegen contracts for the named target or feature area and will fail when rustc, LLVM, target ABI lowering, inline-asm formatting, or debug-info emission changes the checked assembly.

Risks

Assembly tests are sensitive to backend instruction selection, target feature defaults, LLVM version changes, assembler syntax, and platform-specific symbol decoration. Overly strict `CHECK-NEXT` patterns can reject valid scheduling changes, while broad regexes can miss semantic regressions. Target gating in directives is part of the test contract; running without the required LLVM component or target support will skip or fail independently of Rust code behavior.

Test/Build Signals

- Directives: //@ revisions: elfv1-be aix; //@ add-minicore; //@ assembly-output: emit-asm; //@[elfv1-be] compile-flags: --target powerpc64-unknown-linux-gnu; //@[elfv1-be] needs-llvm-components: powerpc; //@[aix] compile-flags: --target powerpc64-ibm-aix; //@[aix] needs-llvm-components: powerpc
- Revisions: //@ revisions: elfv1-be aix
- Compile flags: //@[elfv1-be] compile-flags: --target powerpc64-unknown-linux-gnu; //@[aix] compile-flags: --target powerpc64-ibm-aix
- Target/support gates: //@[elfv1-be] needs-llvm-components: powerpc; //@[aix] needs-llvm-components: powerpc
