# Research: sources/rust/tests/assembly-llvm/cmse.rs

Purpose

This file is a Arm CMSE ABI codegen test. It is compiled by compiletest with assembly output enabled where declared, and its FileCheck comments pin specific backend output rather than runtime behavior.

Important APIs/Data Structures

- Crate attributes: #![crate_type = "lib"]; #![feature(abi_cmse_nonsecure_call, cmse_nonsecure_entry, no_core, lang_items)]; #![no_core]
- Main symbols, helper types, or generated macro cases: lib; entry_point; call_nonsecure
- FileCheck anchors or expected output include: CHECK-LABEL: __acle_se_entry_point:; CHECK-NEXT: entry_point:; CHECK: movs r0, #0; CHECK: movs r1, #0; CHECK: mov r2,; CHECK: mov r3,; CHECK: mov r12,; CHECK: msr apsr_nzcvq,; CHECK: bxns lr; CHECK-LABEL: call_nonsecure; plus 16 more.

Control Flow

Compiletest applies the directives, builds the crate for the selected revision/target, emits assembly when requested, and checks the emitted text against the embedded `CHECK` comments. The Rust code is deliberately small or macro-generated so backend lowering of the named symbols is the primary observable behavior. Where functions call intrinsics, inline assembly, extern ABI hooks, or `black_box`, those calls exist to force stable assembly shapes for the check patterns.

Dependencies

imports use minicore::*;; compiletest `add-minicore` support.

Integration Points

This file integrates with Rust's `tests/assembly-llvm` suite and therefore with compiletest/FileCheck. It protects codegen contracts for the named target or feature area and will fail when rustc, LLVM, target ABI lowering, inline-asm formatting, or debug-info emission changes the checked assembly.

Risks

Assembly tests are sensitive to backend instruction selection, target feature defaults, LLVM version changes, assembler syntax, and platform-specific symbol decoration. Overly strict `CHECK-NEXT` patterns can reject valid scheduling changes, while broad regexes can miss semantic regressions. Target gating in directives is part of the test contract; running without the required LLVM component or target support will skip or fail independently of Rust code behavior.

Test/Build Signals

- Directives: //@ add-minicore; //@ revisions: hard soft; //@ assembly-output: emit-asm; //@ [hard] compile-flags: --target thumbv8m.main-none-eabihf --crate-type lib -Copt-level=1; //@ [soft] compile-flags: --target thumbv8m.main-none-eabi --crate-type lib -Copt-level=1; //@ [hard] needs-llvm-components: arm; //@ [soft] needs-llvm-components: arm
- Revisions: //@ revisions: hard soft
- Compile flags: //@ [hard] compile-flags: --target thumbv8m.main-none-eabihf --crate-type lib -Copt-level=1; //@ [soft] compile-flags: --target thumbv8m.main-none-eabi --crate-type lib -Copt-level=1
- Target/support gates: //@ [hard] needs-llvm-components: arm; //@ [soft] needs-llvm-components: arm
