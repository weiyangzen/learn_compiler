# Research: sources/nasm/travis/test/vmx.asm

## Purpose
This ELF64 fixture exercises VMX/SVM and related virtualization instruction encodings.

## Important APIs/Data Structures
It uses `[bits 64]` and emits instructions including `clgi`, `stgi`, `vmcall`, `vmclear`, `vmfunc`, `vmlaunch`, `vmload`, `vmmcall`, `vmptrld`, `vmptrst`, `vmread`, `vmresume`, `vmrun`, `vmsave`, `vmwrite`, `vmxoff`, `vmxon`, `invept`, `invvpid`, `pvalidate`, `rmpadjust`, `vmgexit`, and REP-prefixed `vmcall` forms.

## Control Flow
The file is a linear list of valid virtualization instructions with representative memory and register operands. It ends by checking REP/REPNE prefix acceptance on `vmcall`.

## Dependencies
It depends on NASM's VMX/SVM/SEV instruction table entries, 64-bit mode encoding, memory operand sizing, and ELF64 output support.

## Integration Points
The paired JSON assembles this as `elf64` with `-Ox`, producing an object and stderr.

## Risks
Virtualization instruction availability flags and prefix rules are specialized; a table refactor could drop obscure forms like `vmgexit` or `pvalidate`. Object output means relocations and section metadata also matter.

## Test/Build Signals
The test should produce `vmx.o` and expected `vmx.stderr` without unexpected errors.
