# Research: sources/rust/tests/assembly-llvm/aarch64-xray.rs

Purpose

This file is a AArch64 assembly codegen regression test. It is compiled by compiletest with assembly output enabled where declared, and its FileCheck comments pin specific backend output rather than runtime behavior.

Important APIs/Data Structures

- Crate attributes: #![crate_type = "lib"]
- Main symbols, helper types, or generated macro cases: xray_func
- FileCheck anchors or expected output include: CHECK-LABEL: xray_func:; CHECK: nop; CHECK: b #32; CHECK-NEXT: nop

Control Flow

Compiletest applies the directives, builds the crate for the selected revision/target, emits assembly when requested, and checks the emitted text against the embedded `CHECK` comments. The Rust code is deliberately small or macro-generated so backend lowering of the named symbols is the primary observable behavior. Where functions call intrinsics, inline assembly, extern ABI hooks, or `black_box`, those calls exist to force stable assembly shapes for the check patterns.

Dependencies

standard/core library facilities selected by the crate attributes and target.

Integration Points

This file integrates with Rust's `tests/assembly-llvm` suite and therefore with compiletest/FileCheck. It protects codegen contracts for the named target or feature area and will fail when rustc, LLVM, target ABI lowering, inline-asm formatting, or debug-info emission changes the checked assembly.

Risks

Assembly tests are sensitive to backend instruction selection, target feature defaults, LLVM version changes, assembler syntax, and platform-specific symbol decoration. Overly strict `CHECK-NEXT` patterns can reject valid scheduling changes, while broad regexes can miss semantic regressions. Target gating in directives is part of the test contract; running without the required LLVM component or target support will skip or fail independently of Rust code behavior.

Test/Build Signals

- Directives: //@ assembly-output: emit-asm; //@ compile-flags: -Zinstrument-xray=always; //@ revisions: aarch64-linux; //@[aarch64-linux] compile-flags: --target=aarch64-unknown-linux-gnu; //@[aarch64-linux] needs-llvm-components: aarch64; //@[aarch64-linux] only-aarch64-unknown-linux-gnu; //@ revisions: aarch64-darwin; //@[aarch64-darwin] compile-flags: --target=aarch64-apple-darwin; //@[aarch64-darwin] needs-llvm-components: aarch64; //@[aarch64-darwin] only-aarch64-apple-darwin
- Revisions: //@ revisions: aarch64-linux; //@ revisions: aarch64-darwin
- Compile flags: //@ compile-flags: -Zinstrument-xray=always; //@[aarch64-linux] compile-flags: --target=aarch64-unknown-linux-gnu; //@[aarch64-darwin] compile-flags: --target=aarch64-apple-darwin
- Target/support gates: //@[aarch64-linux] needs-llvm-components: aarch64; //@[aarch64-linux] only-aarch64-unknown-linux-gnu; //@[aarch64-darwin] needs-llvm-components: aarch64; //@[aarch64-darwin] only-aarch64-apple-darwin
