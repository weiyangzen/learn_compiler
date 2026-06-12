# Research: sources/rust/tests/assembly-llvm/closure-inherit-target-feature.rs

Purpose

This file is a target-feature propagation codegen test. It is compiled by compiletest with assembly output enabled where declared, and its FileCheck comments pin specific backend output rather than runtime behavior.

Important APIs/Data Structures

- Crate attributes: #![crate_type = "rlib"]
- Main symbols, helper types, or generated macro cases: sse41_blend_nofeature; sse41_blend_noinline; sse41_blend_doinline
- FileCheck anchors or expected output include: CHECK-LABEL: {{sse41_blend_nofeature:}}; CHECK-NOT: blendps; CHECK: {{call .*_mm_blend_ps.*}}; CHECK-NOT: blendps; CHECK: ret; CHECK-LABEL: {{sse41_blend_noinline:}}; CHECK-NOT: _mm_blend_ps; CHECK: blendps; CHECK-NOT: _mm_blend_ps; CHECK: ret; plus 7 more.

Control Flow

Compiletest applies the directives, builds the crate for the selected revision/target, emits assembly when requested, and checks the emitted text against the embedded `CHECK` comments. The Rust code is deliberately small or macro-generated so backend lowering of the named symbols is the primary observable behavior. Where functions call intrinsics, inline assembly, extern ABI hooks, or `black_box`, those calls exist to force stable assembly shapes for the check patterns.

Dependencies

imports use std::arch::x86_64::{__m128, _mm_blend_ps};.

Integration Points

This file integrates with Rust's `tests/assembly-llvm` suite and therefore with compiletest/FileCheck. It protects codegen contracts for the named target or feature area and will fail when rustc, LLVM, target ABI lowering, inline-asm formatting, or debug-info emission changes the checked assembly.

Risks

Assembly tests are sensitive to backend instruction selection, target feature defaults, LLVM version changes, assembler syntax, and platform-specific symbol decoration. Overly strict `CHECK-NEXT` patterns can reject valid scheduling changes, while broad regexes can miss semantic regressions. Target gating in directives is part of the test contract; running without the required LLVM component or target support will skip or fail independently of Rust code behavior.

Test/Build Signals

- Directives: //@ only-x86_64; //@ ignore-sgx Tests incompatible with LVI mitigations; //@ assembly-output: emit-asm; //@ compile-flags: -C opt-level=3 -C target-feature=-sse4.1 -C llvm-args=-x86-asm-syntax=intel
- Revisions: None explicit in this file.
- Compile flags: //@ compile-flags: -C opt-level=3 -C target-feature=-sse4.1 -C llvm-args=-x86-asm-syntax=intel
- Target/support gates: //@ only-x86_64; //@ ignore-sgx Tests incompatible with LVI mitigations
