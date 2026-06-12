# Research: sources/rust/tests/assembly-llvm/libs/issue-115339-zip-arrays.rs

Purpose

This file is a issue regression assembly test. It is compiled by compiletest with assembly output enabled where declared, and its FileCheck comments pin specific backend output rather than runtime behavior.

Important APIs/Data Structures

- Crate attributes: None explicit in this file.
- Main symbols, helper types, or generated macro cases: zip_arrays
- FileCheck anchors or expected output include: CHECK-LABEL: zip_arrays:; CHECK-NOT: vpextrb; CHECK-NOT: orb %cl; CHECK: vorps; CHECK: retq

Control Flow

Compiletest applies the directives, builds the crate for the selected revision/target, emits assembly when requested, and checks the emitted text against the embedded `CHECK` comments. The Rust code is deliberately small or macro-generated so backend lowering of the named symbols is the primary observable behavior. Where functions call intrinsics, inline assembly, extern ABI hooks, or `black_box`, those calls exist to force stable assembly shapes for the check patterns.

Dependencies

imports use std::iter;.

Integration Points

This file integrates with Rust's `tests/assembly-llvm` suite and therefore with compiletest/FileCheck. It protects codegen contracts for the named target or feature area and will fail when rustc, LLVM, target ABI lowering, inline-asm formatting, or debug-info emission changes the checked assembly.

Risks

Assembly tests are sensitive to backend instruction selection, target feature defaults, LLVM version changes, assembler syntax, and platform-specific symbol decoration. Overly strict `CHECK-NEXT` patterns can reject valid scheduling changes, while broad regexes can miss semantic regressions. Target gating in directives is part of the test contract; running without the required LLVM component or target support will skip or fail independently of Rust code behavior.

Test/Build Signals

- Directives: //@ assembly-output: emit-asm; //@ compile-flags: --crate-type=lib -Ctarget-cpu=znver3 -Copt-level=3; //@ only-x86_64; //@ ignore-sgx
- Revisions: None explicit in this file.
- Compile flags: //@ compile-flags: --crate-type=lib -Ctarget-cpu=znver3 -Copt-level=3
- Target/support gates: //@ only-x86_64; //@ ignore-sgx
