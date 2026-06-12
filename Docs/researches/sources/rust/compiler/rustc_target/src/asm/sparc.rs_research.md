# Research: sources/rust/compiler/rustc_target/src/asm/sparc.rs

## Purpose
Defines SPARC/SPARC64 inline assembly registers, register classes, SPARC32-specific reservations, type support, and emission formatting.

## Important APIs/Data Structures
- `SparcInlineAsmRegClass`: `reg` and `yreg`.
- `SparcInlineAsmReg`: selected global, out, local, in registers, plus `y`.
- `reserved_g5`: rejects `g5` on SPARC32 because LLVM reserves it.
- `supported_types`: SPARC32 GPRs support `I8/I16/I32`; SPARC64 adds `I64`; `yreg` is clobber-only.

## Control Flow
Macro-generated parsing accepts canonical `rN` and ABI aliases (`g*`, `o*`, `l*`, `i*`). Validation rejects zero register, LLVM-reserved `g1`, system registers `g6/g7`, stack/frame pointers, return address, and SPARC32 `g5`. `emit` prints `%` plus canonical register name.

## Dependencies
Uses `std::fmt`, `FxIndexSet`, `rustc_span::Symbol`, shared asm APIs, and target spec placeholders for validation filter signatures.

## Integration Points
`asm/mod.rs` uses this file for both `InlineAsmArch::Sparc` and `Sparc64`. Type support differs by passed architecture.

## Risks
Comments note unresolved handling for LLVM reserve features and app registers `g2`-`g4`. SPARC32 `I64` support is commented out because LLVM lacks support. Reserved policy may need target-option awareness later.

## Test/Build Signals
Tests should cover SPARC32/SPARC64 type differences, `%` emission, `g5` arch-specific rejection, and reserved pointer/return/system diagnostics.
