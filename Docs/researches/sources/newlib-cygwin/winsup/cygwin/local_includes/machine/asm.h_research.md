# Research: sources/newlib-cygwin/winsup/cygwin/local_includes/machine/asm.h

## Purpose

`machine/asm.h` provides assembler macros for importing BSD assembly code into Cygwin, especially on x86_64 Windows. The macros hide Cygwin/Windows-specific ABI details so assembly routines can be written closer to SysV-style argument conventions.

The header also supplies simple identity and aliasing macros used by imported assembly sources.

## Important APIs/Data Structures

For `__x86_64__`, the header defines:

- `_ALIGN_TEXT`, a `.p2align 4,0x90` text alignment directive.
- `NATIVE_ENTRY(sym)`, which emits `.text`, alignment, `.globl`, `.seh_proc`, and the function label.
- `ENTRY1` through `ENTRY4`, which create a function entry and move Windows x64 ABI argument registers into SysV-style registers.
- `ret`, a macro that restores saved `rsi` and `rdi` from stack shadow space before `retq`.
- `END(sym)`, which emits `.seh_endproc`.

Architecture-independent macros include:

- `__FBSDID(s)`, emitting `.ident s`.
- `STRONG_ALIAS(a, s)`, emitting a global alias symbol.

## Control Flow

Assembly routines using `ENTRYn` start with a standard prologue:

1. Emit symbol and SEH procedure metadata.
2. Save `%rsi` and `%rdi` into the Windows x64 stack shadow space.
3. Move incoming Windows arguments from `%rcx`, `%rdx`, `%r8`, and `%r9` into SysV-style `%rdi`, `%rsi`, `%rdx`, and `%rcx` as needed.
4. Mark the end of the SEH prologue.
5. Execute the imported assembly body.
6. Use the `ret` macro so `%rsi` and `%rdi` are restored before returning.
7. Close the procedure with `END(sym)`.

`NATIVE_ENTRY` is available for routines that intentionally keep native Windows argument registers.

## Dependencies

The x86_64 path depends on GNU assembler syntax and Windows x64 SEH directives such as `.seh_proc`, `.seh_endprologue`, and `.seh_endproc`.

It assumes the Windows x64 calling convention, including caller-provided stack shadow space, and the callee-saved status of `rsi` and `rdi`.

For non-x86_64 builds, the entry macros are not defined. Only `__FBSDID` and `STRONG_ALIAS` remain available.

## Integration Points

The header integrates imported FreeBSD, OpenBSD, or NetBSD assembly with Cygwin's x86_64 ABI. It lets routines authored for Unix-like register conventions enter through Windows-compatible functions.

It also integrates with exception/unwind metadata through SEH directives, which is important for debugging, unwinding, and Windows runtime compatibility.

## Risks

The `ret` macro shadows the assembler instruction name. Assembly sources including this header must use the macro intentionally; a raw `retq` would skip restoration of `%rsi` and `%rdi`.

The macros assume stack shadow space is available and correctly aligned at entry. Nonstandard call sites or hand-written wrappers can break that assumption.

Only up to four arguments are covered. Routines with more arguments or floating-point/vector arguments need additional handling.

Architecture coverage is partial. Code using `ENTRY1` through `ENTRY4` will not assemble on non-x86_64 targets unless another header path supplies equivalents.

## Test/Build Signals

Build signals are assembler-level: imported assembly should assemble with GAS, accept the SEH directives, and link with the expected exported symbols.

Runtime validation should call assembly routines with one through four integer/pointer arguments and verify both correct argument remapping and preservation of `%rsi`/`%rdi`. Unwind or debugger tests should confirm the emitted SEH procedure metadata is valid.
