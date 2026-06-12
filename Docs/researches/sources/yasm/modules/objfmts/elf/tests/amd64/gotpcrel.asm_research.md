# Research: sources/yasm/modules/objfmts/elf/tests/amd64/gotpcrel.asm

## Purpose
This fixture tests AMD64 GOT and GOTPCREL relocation selection, including automatic promotion from relative GOT references to GOTPCREL.

## Important APIs/Data Structures
The source defines local label `var` and emits four `mov rax, [...]` instructions using `var wrt ..got`, `var wrt ..gotpcrel`, `[rel var wrt ..got]`, and `[rel var wrt ..gotpcrel]`.

## Control Flow
The fixture is straight-line instruction data. The important behavior is operand interpretation and relocation generation.

## Dependencies
The test depends on the AMD64 parser's `rel` handling, the ELF special symbols `..got` and `..gotpcrel`, and the AMD64 machine handler's relocation mapping.

## Integration Points
It directly checks the branch in the AMD64 handler that maps PC-relative `R_X86_64_GOT32` requests to `R_X86_64_GOTPCREL`. It also exercises `elf_objfmt_output_value()` WRT validation.

## Risks
The comment questions whether one form should be an error or warning, so behavior may encode historical compatibility. Changing diagnostics or promotion rules can break expected fixture output.

## Test/Build Signals
The test should match `gotpcrel.hex` under `elf_amd64_test.sh`. Differences point to GOT/GOTPCREL relocation selection or warning behavior.
