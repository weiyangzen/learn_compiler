# Research: sources/rust/tests/assembly-llvm/c-variadic/mips.rs

Purpose

This file is a C variadic ABI lowering assembly test. It is compiled by compiletest with assembly output enabled where declared, and its FileCheck comments pin specific backend output rather than runtime behavior.

Important APIs/Data Structures

- Crate attributes: #![feature(c_variadic, no_core, lang_items, intrinsics, rustc_attrs, asm_experimental_arch)]; #![no_core]; #![crate_type = "lib"]
- Main symbols, helper types, or generated macro cases: VaListInner; VaList; va_arg; read_f64; read_i32; read_i64; read_ptr
- FileCheck anchors or expected output include: CHECK-LABEL: read_f64; CHECK-LABEL: read_i32; CHECK-LABEL: read_i64

Control Flow

Compiletest applies the directives, builds the crate for the selected revision/target, emits assembly when requested, and checks the emitted text against the embedded `CHECK` comments. The Rust code is deliberately small or macro-generated so backend lowering of the named symbols is the primary observable behavior. Where functions call intrinsics, inline assembly, extern ABI hooks, or `black_box`, those calls exist to force stable assembly shapes for the check patterns.

Dependencies

imports use minicore::*;; extern declarations/ABIs such as unsafe extern "C" fn read_f64(ap: &mut VaList<'_>) -> f64 {; unsafe extern "C" fn read_i32(ap: &mut VaList<'_>) -> i32 {; unsafe extern "C" fn read_i64(ap: &mut VaList<'_>) -> i64 {; unsafe extern "C" fn read_ptr(ap: &mut VaList<'_>) -> *const u8 {; compiletest `add-minicore` support.

Integration Points

This file integrates with Rust's `tests/assembly-llvm` suite and therefore with compiletest/FileCheck. It protects codegen contracts for the named target or feature area and will fail when rustc, LLVM, target ABI lowering, inline-asm formatting, or debug-info emission changes the checked assembly.

Risks

Assembly tests are sensitive to backend instruction selection, target feature defaults, LLVM version changes, assembler syntax, and platform-specific symbol decoration. Overly strict `CHECK-NEXT` patterns can reject valid scheduling changes, while broad regexes can miss semantic regressions. Target gating in directives is part of the test contract; running without the required LLVM component or target support will skip or fail independently of Rust code behavior.

Test/Build Signals

- Directives: //@ add-minicore; //@ assembly-output: emit-asm; //@ revisions: MIPS MIPS64 MIPS64EL; //@ [MIPS] compile-flags: -Copt-level=3 --target mips-unknown-linux-gnu; //@ [MIPS] needs-llvm-components: mips; //@ [MIPS64] compile-flags: -Copt-level=3 --target mipsisa64r6-unknown-linux-gnuabi64; //@ [MIPS64] needs-llvm-components: mips; //@ [MIPS64EL] compile-flags: -Copt-level=3 --target mips64el-unknown-linux-gnuabi64; //@ [MIPS64EL] needs-llvm-components: mips
- Revisions: //@ revisions: MIPS MIPS64 MIPS64EL
- Compile flags: //@ [MIPS] compile-flags: -Copt-level=3 --target mips-unknown-linux-gnu; //@ [MIPS64] compile-flags: -Copt-level=3 --target mipsisa64r6-unknown-linux-gnuabi64; //@ [MIPS64EL] compile-flags: -Copt-level=3 --target mips64el-unknown-linux-gnuabi64
- Target/support gates: //@ [MIPS] needs-llvm-components: mips; //@ [MIPS64] needs-llvm-components: mips; //@ [MIPS64EL] needs-llvm-components: mips
