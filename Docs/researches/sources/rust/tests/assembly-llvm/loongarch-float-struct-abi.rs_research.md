# Research: sources/rust/tests/assembly-llvm/loongarch-float-struct-abi.rs

Purpose

This file is a LoongArch ABI assembly test. It is compiled by compiletest with assembly output enabled where declared, and its FileCheck comments pin specific backend output rather than runtime behavior.

Important APIs/Data Structures

- Crate attributes: #![feature(no_core, lang_items)]; #![no_std]; #![no_core]; #![crate_type = "lib"]
- Main symbols, helper types, or generated macro cases: Aligned; Padded; Packed; take_padded; get_padded; take_packed; get_packed; pass_padded; ret_padded; call_padded; receive_padded; pass_packed; ret_packed; call_packed; plus 1 more.
- FileCheck anchors or expected output include: CHECK-LABEL: pass_padded; CHECK: st.b $a1, $a0, 0; CHECK-NEXT: fst.d $fa0, $a0, 64; CHECK-NEXT: ret; CHECK-LABEL: ret_padded; CHECK: fld.d $fa0, $a0, 64; CHECK-NEXT: ld.b $a0, $a0, 0; CHECK-NEXT: ret; CHECK: fld.d $fa0, $a0, 64; CHECK-NEXT: ld.b $a0, $a0, 0; plus 44 more.

Control Flow

Compiletest applies the directives, builds the crate for the selected revision/target, emits assembly when requested, and checks the emitted text against the embedded `CHECK` comments. The Rust code is deliberately small or macro-generated so backend lowering of the named symbols is the primary observable behavior. Where functions call intrinsics, inline assembly, extern ABI hooks, or `black_box`, those calls exist to force stable assembly shapes for the check patterns.

Dependencies

imports use minicore::*;; extern declarations/ABIs such as extern "C" {; extern "C" fn pass_padded(out: &mut Padded, x: Padded) {; extern "C" fn ret_padded(x: &Padded) -> Padded {; extern "C" fn call_padded(x: &Padded) {; plus 5 more.; compiletest `add-minicore` support.

Integration Points

This file integrates with Rust's `tests/assembly-llvm` suite and therefore with compiletest/FileCheck. It protects codegen contracts for the named target or feature area and will fail when rustc, LLVM, target ABI lowering, inline-asm formatting, or debug-info emission changes the checked assembly.

Risks

Assembly tests are sensitive to backend instruction selection, target feature defaults, LLVM version changes, assembler syntax, and platform-specific symbol decoration. Overly strict `CHECK-NEXT` patterns can reject valid scheduling changes, while broad regexes can miss semantic regressions. Target gating in directives is part of the test contract; running without the required LLVM component or target support will skip or fail independently of Rust code behavior.

Test/Build Signals

- Directives: //@ add-minicore; //@ assembly-output: emit-asm; //@ compile-flags: -Copt-level=3 --target loongarch64-unknown-linux-gnu; //@ needs-llvm-components: loongarch
- Revisions: None explicit in this file.
- Compile flags: //@ compile-flags: -Copt-level=3 --target loongarch64-unknown-linux-gnu
- Target/support gates: //@ needs-llvm-components: loongarch
