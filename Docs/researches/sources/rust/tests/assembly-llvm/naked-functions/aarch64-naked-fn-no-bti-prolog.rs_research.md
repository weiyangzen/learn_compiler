# Research: sources/rust/tests/assembly-llvm/naked-functions/aarch64-naked-fn-no-bti-prolog.rs

Purpose

This file is a naked function assembly test. It is compiled by compiletest with assembly output enabled where declared, and its FileCheck comments pin specific backend output rather than runtime behavior.

Important APIs/Data Structures

- Crate attributes: #![crate_type = "lib"]
- Main symbols, helper types, or generated macro cases: _hlt
- FileCheck anchors or expected output include: CHECK-NOT: hint #34; CHECK: hlt #0x1

Control Flow

Compiletest applies the directives, builds the crate for the selected revision/target, emits assembly when requested, and checks the emitted text against the embedded `CHECK` comments. The Rust code is deliberately small or macro-generated so backend lowering of the named symbols is the primary observable behavior. Where functions call intrinsics, inline assembly, extern ABI hooks, or `black_box`, those calls exist to force stable assembly shapes for the check patterns.

Dependencies

imports use std::arch::naked_asm;; extern declarations/ABIs such as pub extern "C" fn _hlt() -> ! {.

Integration Points

This file integrates with Rust's `tests/assembly-llvm` suite and therefore with compiletest/FileCheck. It protects codegen contracts for the named target or feature area and will fail when rustc, LLVM, target ABI lowering, inline-asm formatting, or debug-info emission changes the checked assembly.

Risks

Assembly tests are sensitive to backend instruction selection, target feature defaults, LLVM version changes, assembler syntax, and platform-specific symbol decoration. Overly strict `CHECK-NEXT` patterns can reject valid scheduling changes, while broad regexes can miss semantic regressions. Target gating in directives is part of the test contract; running without the required LLVM component or target support will skip or fail independently of Rust code behavior.

Test/Build Signals

- Directives: //@ compile-flags: -C no-prepopulate-passes -Zbranch-protection=bti -Cunsafe-allow-abi-mismatch=branch-protection; //@ assembly-output: emit-asm; //@ needs-asm-support; //@ only-aarch64
- Revisions: None explicit in this file.
- Compile flags: //@ compile-flags: -C no-prepopulate-passes -Zbranch-protection=bti -Cunsafe-allow-abi-mismatch=branch-protection
- Target/support gates: //@ needs-asm-support; //@ only-aarch64
