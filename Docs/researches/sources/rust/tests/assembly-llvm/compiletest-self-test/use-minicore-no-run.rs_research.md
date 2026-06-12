# Research: sources/rust/tests/assembly-llvm/compiletest-self-test/use-minicore-no-run.rs

Purpose

This file is a compiletest self-test. It intentionally combines `add-minicore` with `run-pass` and `should-fail` to verify that compiletest rejects that incompatible mode combination.

Important APIs/Data Structures

- Crate attributes: None explicit in this file.
- Main symbols, helper types, or generated macro cases: None explicit in this file.
- FileCheck anchors or expected output include: None explicit in this file.

Control Flow

Compiletest applies the directives, builds the crate for the selected revision/target, emits assembly when requested, and checks the emitted text against the embedded `CHECK` comments. The Rust code is deliberately small or macro-generated so backend lowering of the named symbols is the primary observable behavior. Where functions call intrinsics, inline assembly, extern ABI hooks, or `black_box`, those calls exist to force stable assembly shapes for the check patterns.

Dependencies

compiletest `add-minicore` support.

Integration Points

This file integrates with Rust's `tests/assembly-llvm` suite and therefore with compiletest/FileCheck. It protects codegen contracts for the named target or feature area and will fail when rustc, LLVM, target ABI lowering, inline-asm formatting, or debug-info emission changes the checked assembly.

Risks

Assembly tests are sensitive to backend instruction selection, target feature defaults, LLVM version changes, assembler syntax, and platform-specific symbol decoration. Overly strict `CHECK-NEXT` patterns can reject valid scheduling changes, while broad regexes can miss semantic regressions. Target gating in directives is part of the test contract; running without the required LLVM component or target support will skip or fail independently of Rust code behavior.

Test/Build Signals

- Directives: //@ add-minicore; //@ run-pass; //@ should-fail
- Revisions: None explicit in this file.
- Compile flags: None explicit in this file.
- Target/support gates: None explicit in this file.
