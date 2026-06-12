# Research: sources/rust/tests/assembly-llvm/cstring-merging.rs

Purpose

This file is a C string constant emission test. It is compiled by compiletest with assembly output enabled where declared, and its FileCheck comments pin specific backend output rather than runtime behavior.

Important APIs/Data Structures

- Crate attributes: None explicit in this file.
- Main symbols, helper types, or generated macro cases: CSTR; cstr; CStr; manual_cstr; str
- FileCheck anchors or expected output include: CHECK: .section .rodata.str1.{{[12]}},"aMS"; CHECK: {{(\.L|\$)}}anon.{{.+}}:; CHECK-NEXT: .{{asciz|string}} "foo"; CHECK-NOT: .section; CHECK: {{(\.L|\$)}}anon.{{.+}}:; CHECK-NEXT: .{{asciz|string}} "bar"; CHECK-NOT: .section; CHECK: {{(\.L|\$)}}anon.{{.+}}:; CHECK-NEXT: .{{asciz|string}} "baz"

Control Flow

Compiletest applies the directives, builds the crate for the selected revision/target, emits assembly when requested, and checks the emitted text against the embedded `CHECK` comments. The Rust code is deliberately small or macro-generated so backend lowering of the named symbols is the primary observable behavior. Where functions call intrinsics, inline assembly, extern ABI hooks, or `black_box`, those calls exist to force stable assembly shapes for the check patterns.

Dependencies

imports use std::ffi::CStr;.

Integration Points

This file integrates with Rust's `tests/assembly-llvm` suite and therefore with compiletest/FileCheck. It protects codegen contracts for the named target or feature area and will fail when rustc, LLVM, target ABI lowering, inline-asm formatting, or debug-info emission changes the checked assembly.

Risks

Assembly tests are sensitive to backend instruction selection, target feature defaults, LLVM version changes, assembler syntax, and platform-specific symbol decoration. Overly strict `CHECK-NEXT` patterns can reject valid scheduling changes, while broad regexes can miss semantic regressions. Target gating in directives is part of the test contract; running without the required LLVM component or target support will skip or fail independently of Rust code behavior.

Test/Build Signals

- Directives: //@ only-linux; //@ assembly-output: emit-asm; //@ compile-flags: --crate-type=lib -Copt-level=3 -Cllvm-args=-enable-global-merge=0; //@ edition: 2024
- Revisions: None explicit in this file.
- Compile flags: //@ compile-flags: --crate-type=lib -Copt-level=3 -Cllvm-args=-enable-global-merge=0
- Target/support gates: //@ only-linux
