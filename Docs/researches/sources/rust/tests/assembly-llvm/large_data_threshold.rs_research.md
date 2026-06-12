# Research: sources/rust/tests/assembly-llvm/large_data_threshold.rs

Purpose

This file is a large data section placement test. It is compiled by compiletest with assembly output enabled where declared, and its FileCheck comments pin specific backend output rather than runtime behavior.

Important APIs/Data Structures

- Crate attributes: #![feature(no_core, lang_items)]; #![no_std]; #![no_core]; #![crate_type = "lib"]
- Main symbols, helper types, or generated macro cases: drop_glue; U; V; W; X; Y; Z
- FileCheck anchors or expected output include: CHECK: .section .data.U,; CHECK-NOT: .section; CHECK: U:; CHECK: .section .bss.V,; CHECK-NOT: .section; CHECK: V:; CHECK: .section .data.W,; CHECK-NOT: .section; CHECK: W:; CHECK: .section .bss.X,; plus 8 more.

Control Flow

Compiletest applies the directives, builds the crate for the selected revision/target, emits assembly when requested, and checks the emitted text against the embedded `CHECK` comments. The Rust code is deliberately small or macro-generated so backend lowering of the named symbols is the primary observable behavior. Where functions call intrinsics, inline assembly, extern ABI hooks, or `black_box`, those calls exist to force stable assembly shapes for the check patterns.

Dependencies

standard/core library facilities selected by the crate attributes and target.

Integration Points

This file integrates with Rust's `tests/assembly-llvm` suite and therefore with compiletest/FileCheck. It protects codegen contracts for the named target or feature area and will fail when rustc, LLVM, target ABI lowering, inline-asm formatting, or debug-info emission changes the checked assembly.

Risks

Assembly tests are sensitive to backend instruction selection, target feature defaults, LLVM version changes, assembler syntax, and platform-specific symbol decoration. Overly strict `CHECK-NEXT` patterns can reject valid scheduling changes, while broad regexes can miss semantic regressions. Target gating in directives is part of the test contract; running without the required LLVM component or target support will skip or fail independently of Rust code behavior.

Test/Build Signals

- Directives: //@ assembly-output: emit-asm; //@ compile-flags: -Ccode-model=medium -Zlarge-data-threshold=4; //@ compile-flags: --target=x86_64-unknown-linux-gnu; //@ needs-llvm-components: x86
- Revisions: None explicit in this file.
- Compile flags: //@ compile-flags: -Ccode-model=medium -Zlarge-data-threshold=4; //@ compile-flags: --target=x86_64-unknown-linux-gnu
- Target/support gates: //@ needs-llvm-components: x86
