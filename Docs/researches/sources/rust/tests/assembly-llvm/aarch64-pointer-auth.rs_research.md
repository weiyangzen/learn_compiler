# Research: sources/rust/tests/assembly-llvm/aarch64-pointer-auth.rs

Purpose

This file is a AArch64 assembly codegen regression test. It is compiled by compiletest with assembly output enabled where declared, and its FileCheck comments pin specific backend output rather than runtime behavior.

Important APIs/Data Structures

- Crate attributes: #![feature(no_core, lang_items)]; #![no_std]; #![no_core]; #![crate_type = "lib"]
- Main symbols, helper types, or generated macro cases: test
- FileCheck anchors or expected output include: None explicit in this file.

Control Flow

Compiletest applies the directives, builds the crate for the selected revision/target, emits assembly when requested, and checks the emitted text against the embedded `CHECK` comments. The Rust code is deliberately small or macro-generated so backend lowering of the named symbols is the primary observable behavior. Where functions call intrinsics, inline assembly, extern ABI hooks, or `black_box`, those calls exist to force stable assembly shapes for the check patterns.

Dependencies

imports use minicore::*;; compiletest `add-minicore` support.

Integration Points

This file integrates with Rust's `tests/assembly-llvm` suite and therefore with compiletest/FileCheck. It protects codegen contracts for the named target or feature area and will fail when rustc, LLVM, target ABI lowering, inline-asm formatting, or debug-info emission changes the checked assembly.

Risks

Assembly tests are sensitive to backend instruction selection, target feature defaults, LLVM version changes, assembler syntax, and platform-specific symbol decoration. Overly strict `CHECK-NEXT` patterns can reject valid scheduling changes, while broad regexes can miss semantic regressions. Target gating in directives is part of the test contract; running without the required LLVM component or target support will skip or fail independently of Rust code behavior.

Test/Build Signals

- Directives: //@ add-minicore; //@ revisions: GCS PACRET PAUTHLR_NOP PAUTHLR; //@ assembly-output: emit-asm; //@ needs-llvm-components: aarch64; //@ compile-flags: --target aarch64-unknown-linux-gnu; //@ [GCS] ignore-apple (XCode version needs updating); //@ [GCS] compile-flags: -Z branch-protection=gcs; //@ [PACRET] compile-flags: -Z branch-protection=pac-ret,leaf; //@ [PAUTHLR_NOP] compile-flags: -Z branch-protection=pac-ret,pc,leaf; //@ [PAUTHLR] compile-flags: -C target-feature=+pauth-lr -Z branch-protection=pac-ret,pc,leaf
- Revisions: //@ revisions: GCS PACRET PAUTHLR_NOP PAUTHLR
- Compile flags: //@ compile-flags: --target aarch64-unknown-linux-gnu; //@ [GCS] compile-flags: -Z branch-protection=gcs; //@ [PACRET] compile-flags: -Z branch-protection=pac-ret,leaf; //@ [PAUTHLR_NOP] compile-flags: -Z branch-protection=pac-ret,pc,leaf; //@ [PAUTHLR] compile-flags: -C target-feature=+pauth-lr -Z branch-protection=pac-ret,pc,leaf
- Target/support gates: //@ needs-llvm-components: aarch64; //@ [GCS] ignore-apple (XCode version needs updating)
