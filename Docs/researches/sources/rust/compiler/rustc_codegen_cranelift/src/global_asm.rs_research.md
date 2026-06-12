# Research: sources/rust/compiler/rustc_codegen_cranelift/src/global_asm.rs

## Purpose

This file collects and compiles `global_asm!` text for AOT codegen. It implements rustc's assembly codegen trait for a text buffer, handles symbol and constant placeholders, chooses assembler configuration, and emits a separate object file for global assembly.

## Important APIs/Data Structures

- `GlobalAsmContext<'a, 'tcx>`: carries `TyCtxt` and a mutable `String` buffer.
- `AsmCodegenMethods` implementation: appends global asm template pieces and resolves mangled names.
- `codegen_global_asm_inner`: converts template pieces and operands into assembly text.
- `GlobalAsmConfig`: stores assembler path, target string, and output filenames.
- `GlobalAsmConfig::new`: builds configuration from the current toolchain and target tuple.
- `compile_global_asm(config, cgu_name, global_asm)`: assembles non-empty global asm into an object file.
- `add_file_stem_postfix`: adds suffixes such as `.asm` before a path extension.

## Control Flow

`codegen_global_asm_inner` detects x86 syntax needs, emits `.intel_syntax noprefix` or `.att_syntax`, appends string pieces, and resolves placeholders. Constant operands are inserted directly. Function and static symbol operands optionally report unsupported-feature errors when `inline_asm_sym` is disabled, then use rustc symbol names with Darwin underscore handling and escaped symbol names. The function appends a trailing newline and resets x86 syntax to `.att_syntax`.

`compile_global_asm` returns `Ok(None)` for empty input. Otherwise it strips LLVM-style `//` comments, computes the `.asm.o` path, and either invokes GNU `as` when `CG_CLIF_FORCE_GNU_AS` is set at compile time or invokes the current rustc executable with LLVM backend to compile a synthetic `global_asm!` staticlib object. It writes the assembly through stdin and returns an error if the subprocess exits unsuccessfully.

## Dependencies

The file depends on rustc AST inline assembly template structures, rustc_codegen_ssa asm traits, rustc layout helper traits, target architecture metadata, local toolchain lookup, and output filename handling. It also uses `std::process::Command`, `Stdio`, and `Write` for assembler subprocess interaction.

## Integration Points

AOT codegen passes a `GlobalAsmContext` to rustc_codegen_ssa helpers for `global_asm!` and naked assembly. The AOT driver later calls `compile_global_asm` and records the resulting object as a companion module/work product. Symbol mangling must align with both normal codegen symbols and external assembler expectations.

## Risks

- x86 syntax state must be reset or later assembly can be parsed with the wrong syntax.
- `inline_asm_sym` gating reports errors but still formats symbols, so callers must abort on diagnostics.
- Comment stripping removes text after `//` on every line; assembly where `//` is meaningful would be affected.
- The rustc-as-assembler path escapes braces and relies on unstable features and `-Zcodegen-backend=llvm`.
- JSON targets need `-Zunstable-options`; target string extraction differs for target tuples and target JSON paths.

## Test/Build Signals

Signals include AOT builds containing `global_asm!`, x86 Intel and AT&T syntax assembly, symbol operands on Darwin and non-Darwin targets, naked functions emitted as assembly, forced GNU assembler builds, and incremental builds preserving `.asm.o` work products. Failures appear as span diagnostics for unsupported sym operands or `Failed to assemble` errors containing the generated assembly.
