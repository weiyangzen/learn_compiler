# Research: sources/rust/tests/assembly-llvm/is_aligned.rs

Purpose

This file is a pointer alignment codegen test. It is compiled by compiletest with assembly output enabled where declared, and its FileCheck comments pin specific backend output rather than runtime behavior.

Important APIs/Data Structures

- Crate attributes: #![crate_type = "rlib"]; #![feature(core_intrinsics)]; #![feature(pointer_is_aligned_to)]
- Main symbols, helper types, or generated macro cases: is_aligned_to_unchecked; is_aligned_1; is_aligned_2; is_aligned_4; is_aligned_8
- FileCheck anchors or expected output include: CHECK-LABEL: is_aligned_to_unchecked; CHECK: decq; CHECK-NEXT: testq; CHECK-NEXT: sete; CHECK: retq; CHECK-LABEL: is_aligned_1; CHECK: movb $1; CHECK: retq; CHECK-LABEL: is_aligned_2; CHECK: testb $1; plus 10 more.

Control Flow

Compiletest applies the directives, builds the crate for the selected revision/target, emits assembly when requested, and checks the emitted text against the embedded `CHECK` comments. The Rust code is deliberately small or macro-generated so backend lowering of the named symbols is the primary observable behavior. Where functions call intrinsics, inline assembly, extern ABI hooks, or `black_box`, those calls exist to force stable assembly shapes for the check patterns.

Dependencies

standard/core library facilities selected by the crate attributes and target.

Integration Points

This file integrates with Rust's `tests/assembly-llvm` suite and therefore with compiletest/FileCheck. It protects codegen contracts for the named target or feature area and will fail when rustc, LLVM, target ABI lowering, inline-asm formatting, or debug-info emission changes the checked assembly.

Risks

Assembly tests are sensitive to backend instruction selection, target feature defaults, LLVM version changes, assembler syntax, and platform-specific symbol decoration. Overly strict `CHECK-NEXT` patterns can reject valid scheduling changes, while broad regexes can miss semantic regressions. Target gating in directives is part of the test contract; running without the required LLVM component or target support will skip or fail independently of Rust code behavior.

Test/Build Signals

- Directives: //@ assembly-output: emit-asm; //@ only-x86_64; //@ ignore-sgx; //@ revisions: opt-speed opt-size; //@ [opt-speed] compile-flags: -Copt-level=2 -Cdebug-assertions=no; //@ [opt-size] compile-flags: -Copt-level=s -Cdebug-assertions=no
- Revisions: //@ revisions: opt-speed opt-size
- Compile flags: //@ [opt-speed] compile-flags: -Copt-level=2 -Cdebug-assertions=no; //@ [opt-size] compile-flags: -Copt-level=s -Cdebug-assertions=no
- Target/support gates: //@ only-x86_64; //@ ignore-sgx
